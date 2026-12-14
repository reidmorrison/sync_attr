sync_attr
=========

Thread-safe Ruby class and instance attributes

* http://github.com/reidmorrison/sync_attr

## Status: deprecated

sync_attr is deprecated and no longer maintained. No further releases are planned,
and this repository will be archived.

Use [concurrent-ruby](https://github.com/ruby-concurrency/concurrent-ruby) instead.
It provides thread-safe lazy initialization and atomic updates, it is actively
maintained, and every Rails application already has it, because Active Support
depends on it. See [Migrating to concurrent-ruby](#migrating-to-concurrent-ruby).

sync_attr 2.0.0 stays on RubyGems, so applications that depend on it still install.

### Known issue: lazy instance attributes can initialize more than once

When several threads read a `sync_attr_reader` or `sync_attr_accessor` attribute of a
new object at the same time, its initializer block can run more than once, and those
threads can receive different values. This has been reproduced on JRuby, where threads
run in parallel. On CRuby (MRI) the global VM lock makes it much less likely, but does
not rule it out. Class attributes (`sync_cattr_*` and `sync_mattr_*`) are not affected.

This will not be fixed. Move these attributes to concurrent-ruby as shown in
[Instance attributes](#instance-attributes).

## Migrating to concurrent-ruby

Rails applications already have concurrent-ruby. Otherwise add it to your Gemfile:

```ruby
gem "concurrent-ruby"
```

Where your code required sync_attr, require concurrent-ruby instead:

```ruby
require "concurrent"
```

Then replace each attribute:

| sync_attr | concurrent-ruby |
|---|---|
| `sync_cattr_reader :name do ... end` | [`Concurrent::Delay`](#lazy-class-attribute) in a constant |
| `sync_cattr_accessor :name`, `sync_cattr_writer :name` | [`Concurrent::AtomicReference`](#class-attribute-with-a-writer) in a constant |
| `sync_cattr_accessor :name do ... end` with a slow initializer | [`Concurrent::Map`](#lazy-class-attribute-with-a-writer) in a constant |
| `sync_attr_reader`, `sync_attr_writer`, `sync_attr_accessor` | The same types, [created in `initialize`](#instance-attributes) |
| Assigning a Proc to a writer: `Counter.count = Proc.new { \|count\| count + 1 }` | `AtomicReference#update` or `Map#compute` |

`sync_mattr_reader`, `sync_mattr_writer` and `sync_mattr_accessor` are aliases of the
`sync_cattr_*` methods and migrate the same way.

### Lazy class attribute

Before:

```ruby
class Settings
  sync_cattr_reader :config do
    YAML.load_file("config/settings.yml")
  end
end

Settings.config
```

After:

```ruby
class Settings
  CONFIG = Concurrent::Delay.new { YAML.load_file("config/settings.yml") }
  private_constant :CONFIG

  def self.config
    CONFIG.value!
  end
end

Settings.config
```

As with sync_attr, the block runs on the first call to `Settings.config`, other threads
that call it meanwhile wait for the result, and every caller gets the same object.
Subclasses of `Settings` share the value, as they did with sync_attr.

Call `value!`, not `value`: if the block raises an error, `value` returns `nil`, while
`value!` raises the error. A `Delay` does not run its block again after an error; see
[Differences to watch for](#differences-to-watch-for).

`private_constant` keeps the `Delay` itself out of the class's public interface.

### Class attribute with a writer

Before:

```ruby
class Counter
  sync_cattr_accessor :count do
    0
  end
end

Counter.count = 5
Counter.count = Proc.new { |count| count + 1 }
```

After:

```ruby
class Counter
  COUNT = Concurrent::AtomicReference.new(0)
  private_constant :COUNT

  def self.count
    COUNT.get
  end

  def self.count=(count)
    COUNT.set(count)
  end

  # Replaces assigning a Proc to the writer
  def self.update_count(&block)
    COUNT.update(&block)
  end
end

Counter.count = 5
Counter.update_count { |count| count + 1 }
```

`update` passes the current value to the block and stores the result, unless another
thread changed the value in the meantime: then it runs the block again with the new
value. Keep the block quick and free of side effects. For a plain counter,
`Concurrent::AtomicFixnum` is simpler still.

Here the initial value is cheap, so it is built when the class loads. When the initial
value is slow to build, use a `Concurrent::Map` instead, as shown next.

### Lazy class attribute with a writer

Before:

```ruby
class Settings
  sync_cattr_accessor :timeout do
    load_timeout # slow, for example a database query
  end
end

Settings.timeout = 10
Settings.timeout = Proc.new { |timeout| timeout * 2 }
```

After:

```ruby
class Settings
  TIMEOUT = Concurrent::Map.new
  private_constant :TIMEOUT

  def self.timeout
    TIMEOUT.compute_if_absent(:value) { load_timeout }
  end

  def self.timeout=(timeout)
    TIMEOUT[:value] = timeout
  end

  # Replaces assigning a Proc to the writer
  def self.update_timeout(&block)
    TIMEOUT.compute(:value, &block)
  end
end

Settings.timeout = 10
Settings.update_timeout { |timeout| timeout * 2 }
```

`compute_if_absent` runs its block on the first read, unless a value was written first,
and runs it only once. `compute` runs its block once, under a lock, and passes `nil` if
no value has been set yet, as sync_attr did when a Proc was assigned before the first
read.

Use one `Map` for each attribute: a block given to `compute_if_absent` or `compute`
must not use the same `Map`, or it will deadlock.

### Instance attributes

Before:

```ruby
class Report
  include SyncAttr::Attributes

  sync_attr_reader :summary do
    build_summary
  end

  sync_attr_accessor :status
end
```

After:

```ruby
class Report
  def initialize
    @summary = Concurrent::Delay.new { build_summary }
    @status  = Concurrent::AtomicReference.new
  end

  def summary
    @summary.value!
  end

  def status
    @status.get
  end

  def status=(status)
    @status.set(status)
  end
end
```

Create them in `initialize`, so that they exist before any other thread can see the
object. That is also what avoids the
[known issue](#known-issue-lazy-instance-attributes-can-initialize-more-than-once).
For a lazy instance attribute with a writer, create a `Concurrent::Map` in `initialize`
and use it as shown for class attributes.

### Differences to watch for

* **Errors in an initializer.** When the block raises an error, sync_attr runs it again
  on the next read. A `Concurrent::Delay` runs it only once: it keeps the error, and
  every later call to `value!` raises it again. If the initializer can fail for a
  moment, for example on a network timeout, and should be tried again, use
  `Concurrent::Map#compute_if_absent`, which stores nothing when its block raises.
* **`AtomicReference#update` can run its block more than once.** sync_attr ran an
  assigned Proc once, while holding a lock. If the block has side effects or is slow,
  use `Concurrent::Map#compute`, which runs its block once, under a lock.
* **Returning `nil` from the block given to `Map#compute` removes the value,** so the
  next read runs the `compute_if_absent` block again. sync_attr kept the `nil`.

### Removing sync_attr

sync_attr adds its `sync_cattr_*` and `sync_mattr_*` methods to every class and module.
To find every use, search your code for `sync_attr`, `sync_cattr_`, `sync_mattr_` and
`SyncAttr`. Once none remain, remove `sync_attr` from your Gemfile or gemspec. A use you
missed raises `NoMethodError` as soon as its file is loaded.

If `Gemfile.lock` still lists `sync_attr` after that, a gem you use depends on it.
Older releases of these gems did, and upgrading them removes it:

* semantic_logger 2.18.0 and earlier
* rocketjob 1.2.1 and earlier
* secret_config 0.2.0 and earlier
* active_record_slave 1.1.0 and 1.2.0

## sync_attr reference

The rest of this page documents sync_attr 2.0.0, for code that still uses it.

### Introduction

When working in a multi-threaded environment it is important to ensure that
any attributes that are shared across threads are properly protected to ensure
that inconsistent data is not created. Lazy initializing these safe attributes
improves startup times and only creates resources when they are needed.

For example, without sync_attr if two threads attempt to write to the
same attribute at the same time it is not deterministic what the results will be.
This condition is made worse when two threads attempt to initialize class instance
attributes at the same time that could take a second or longer to complete.

A `sync_cattr_reader` is ideal for holding data loaded from configuration files.
Also, shared objects, such as connection pools can be safely initialized and
shared in this way across hundreds of threads.
Once initialized all reads are shared without locks since no writer is defined.

Aside from safely sharing reads `sync_cattr_accessor` also ensures that data
is not read while it is being modified. The writes are completely thread-safe
ensuring that only one thread is modifying the value at a time and that reads
are suspended until the write is complete.

### Features

* Adds thread-safe accessors for class instance attributes.
* Only one thread can read or write the value at any one time.
* Prevents attributes from being read while it is being updated or initialized for
  the first time.
* Thread-safe attribute lazy initialization.
  Lazy initialization allows class attributes to be loaded only when first read.
  As a result it's value can be read for the first time from a database or
  configuration file once and only when needed.
* Avoids having to create yet another Rails initializer, when the data can be
  fetched or held by a class instance attribute.
* Avoids costly startup initialization when the initialized data may never be accessed.
  For example, when Rake tasks are run, they may not need access to everything in
  the Rails environment.
* Works with Rails and regular Ruby.

### Thread-safe Class Attribute example

Create a reader for a class attribute and lazy initialize its value on the first
attempt to read it. I.e. Lazy initialize the value.

Very useful for initializing shared services that take time to initialize.
In particular services that may not even be called in a specific process,
for example when running rake, or when opening a console.

An optional block can be supplied to initialize the synchronized class attribute
when it is first read. The initializer is thread safe and will block all other
reads to this attribute while it is being initialized. This ensures that the
initializer is only run once and that all threads to call the reader receive the
same value, regardless of how many threads call the reader at the same time.

Example:

```ruby
require 'sync_attr'

# Sample class with lazy initialized Thread-safe Class Attributes
class Person
  # Create a reader for the class attribute :name
  # and lazy initialize the value to 'Joe Bloggs' only on the first
  # call to the reader.
  # Ideal for when :name is loaded from a database or configuration file.
  sync_cattr_reader :name do
    'Joe Bloggs'
  end

  # Create a reader and a writer for the class attribute :age
  # and lazy initialize the value to 21 only on the first
  # call to the reader.
  sync_cattr_accessor :age do
    21
  end
end

puts "The person is #{Person.name} with age #{Person.age}"

Person.age = 22
puts "The person is #{Person.name} now has age #{Person.age}"

# => The person is Joe Bloggs now has age 22

Person.age = Proc.new {|age| age += 1 }
puts "The person is #{Person.name} now has age #{Person.age}"

# => The person is Joe Bloggs now has age 23
```

### Thread-safe Instance Attribute example

Create a reader for an attribute and lazy initialize its value on the first
attempt to read it. I.e. Lazy initialize the value.

An optional block can be supplied to initialize the synchronized attribute
when it is first read. The initializer is thread safe and will block all other
reads to this attribute while it is being initialized. This ensures that the
initializer is only run once per object and that all threads to call the reader
receive the same value, regardless of how many threads call the reader at the same time.

Example:

```ruby
require 'sync_attr'

# Sample class with lazy initialized Thread-safe attributes
class Person
  include SyncAttr::Attributes

  # Create a reader for the thread-safe attribute :name
  # and lazy initialize the value to 'Joe Bloggs' only on the first
  # call to the reader.
  sync_attr_reader :name do
    'Joe Bloggs'
  end

  # Create a thread-safe reader and a writer for the attribute :age
  # and lazy initialize the value to 21 only on the first
  # call to the reader.
  sync_attr_accessor :age do
    21
  end
end

person = Person.new
puts "The person is #{person.name} with age #{person.age}"

# => The person is Joe Bloggs with age 21

person.age = 22
puts "The person is #{person.name} now has age #{person.age}"

# => The person is Joe Bloggs now has age 22

person.age = Proc.new {|age| age += 1 }
puts "The person is #{person.name} now has age #{person.age}"

# => The person is Joe Bloggs now has age 23
```

### Install

  gem install sync_attr

Meta
----

* Code: `git clone git://github.com/reidmorrison/sync_attr.git`
* Home: <https://github.com/reidmorrison/sync_attr>
* Bugs: <http://github.com/reidmorrison/sync_attr/issues>
* Gems: <http://rubygems.org/gems/sync_attr>

This project uses [Semantic Versioning](http://semver.org/).

Authors
-------

Reid Morrison :: reidmo@gmail.com :: @reidmorrison

License
-------

Copyright 2012, 2013, 2014, 2015 Reid Morrison

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
