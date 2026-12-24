Some of the highlights in Steep 2.2 are:

* Faster type checking with less memory ([#2324](https://github.com/soutaro/steep/pull/2324), [#2358](https://github.com/soutaro/steep/pull/2358), [#2368](https://github.com/soutaro/steep/pull/2368))
* Language server improvements, including progress reports while loading the type definitions ([#2331](https://github.com/soutaro/steep/pull/2331), [#2381](https://github.com/soutaro/steep/pull/2381))
* Class singleton types as module self types ([#2376](https://github.com/soutaro/steep/pull/2376))
* Type narrowing of unions of record types ([#2313](https://github.com/soutaro/steep/pull/2313))
* Better typing of blocks and loops with `break` and `next` ([#2355](https://github.com/soutaro/steep/pull/2355), [#2360](https://github.com/soutaro/steep/pull/2360), [#2361](https://github.com/soutaro/steep/pull/2361))

You can install it with `$ gem install steep` or using Bundler.

```rb
gem 'steep', '~> 2.2.0', require: false
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Faster type checking with less memory

**PRs**: [#2324](https://github.com/soutaro/steep/pull/2324), [#2358](https://github.com/soutaro/steep/pull/2358), [#2368](https://github.com/soutaro/steep/pull/2368), [#2284](https://github.com/soutaro/steep/pull/2284), [#2286](https://github.com/soutaro/steep/pull/2286), [#2288](https://github.com/soutaro/steep/pull/2288)

Running `steep check` on the source code of Steep 2.1.0, with four workers and Ruby 4.0:

| | Steep 2.1 (RBS 4.2) | Steep 2.2 (RBS 4.3) |
| --- | --- | --- |
| Time | 26.3s | 12.4s |
| Peak memory of all processes | 2,145MB | 900MB |

* Steep 2.1 loaded the type definitions in each of the worker processes. Steep 2.2 loads them once in the main process and forks the workers from it, so that the workers share the memory.
* The targets in a `Steepfile` share the type definitions they have in common.
* The methods of a class are processed when they are used, with the [on-demand method resolution of RBS 4.3](https://github.com/ruby/rbs/wiki/Release-Note-4.3#faster-definition-building).
* The results of subtyping checks and the methods of types are reused more often.

The workers are started as separate processes as before when `fork` is not available, like on Windows, or `--steep-command` is given.

## Language server improvements

**PRs**: [#2381](https://github.com/soutaro/steep/pull/2381), [#2331](https://github.com/soutaro/steep/pull/2331), [#2357](https://github.com/soutaro/steep/pull/2357), [#2332](https://github.com/soutaro/steep/pull/2332)

* Editors that support work done progress, like VS Code, show the progress of loading the type definitions when the language server starts, and of updating them after you edit an RBS file. ([#2381](https://github.com/soutaro/steep/pull/2381))
* Editing the comments in an RBS file doesn't type check the Ruby files that depend on it again. Steep now detects if the declarations in the file are changed. ([#2331](https://github.com/soutaro/steep/pull/2331))
* Adding or removing a type updates the references to the type name in the other files. They were not updated until you edited the files. ([#2357](https://github.com/soutaro/steep/pull/2357))
* Hover, completion, signature help, and go-to-definition are answered by the main process, and the dedicated worker process for them is removed. ([#2332](https://github.com/soutaro/steep/pull/2332))

## Class singleton types as module self types

**PR**: [#2376](https://github.com/soutaro/steep/pull/2376)

Steep supports `singleton(C)` as the self type of a module, which is [introduced in RBS 4.3](https://github.com/ruby/rbs/wiki/Release-Note-4.3#class-singleton-types-as-module-self-types). The methods of the module can call the class methods of the class, and `extend`ing the module to other classes is reported.

```rbs
class Model
  def self.find: (Integer) -> instance
end

module ClassMethods : singleton(Model)
  def find_or_raise: (Integer) -> Model
end

class User < Model
  extend ClassMethods     # OK
end

class Other
  extend ClassMethods     # RBS::ModuleSelfTypeError
end
```

```ruby
module ClassMethods
  def find_or_raise(id)
    find(id) || raise     # Calls `Model.find`
  end
end
```

## Type narrowing of unions of record types

**PR**: [#2313](https://github.com/soutaro/steep/pull/2313)

Testing the value of a key narrows the union of record types, when the key has a different literal type in each of the records. It works with `if`, `unless`, and `case`.

```rbs
type circle = { type: :circle, radius: Integer }
type square = { type: :square, side: Integer }

class Area
  def area: (circle | square) -> Integer
end
```

```ruby
class Area
  def area(shape)
    if shape[:type] == :circle
      shape[:radius] * shape[:radius] * 3    # `shape` is `circle`
    else
      shape[:side] * shape[:side]            # `shape` is `square`
    end
  end
end
```

## Typing blocks and loops with `break` and `next`

**PRs**: [#2355](https://github.com/soutaro/steep/pull/2355), [#2360](https://github.com/soutaro/steep/pull/2360), [#2361](https://github.com/soutaro/steep/pull/2361)

The value of `break` is included in the type of the method call with the block. It used to be reported as `Ruby::BreakTypeMismatch`, unless you had a `@type break` annotation.

```ruby
found = [1, 2, 3].each {|i| break i.to_s if i > 1 }    # `Array[Integer] | String`
```

It works for `while`, `until`, and `for` loops too. The value of `next` is included in the type of the block in the same way.

A multiple assignment from a generic method with a block has the types from the block. The variables were `untyped` before.

```ruby
# def measure: [T] (String) { () -> T } -> T

a, b = measure("load") { [1, "foo"] }    # `a` is `Integer`, and `b` is `String`
```

## `instance` and `class` types in singleton methods

**PR**: [#2374](https://github.com/soutaro/steep/pull/2374)

`instance` and `class` types are resolved correctly in the methods defined in `class << self` and by `def Foo.bar`. They work in the same way as the methods defined by `def self.bar`.

```rbs
class Foo
  def self.build: () -> instance
end
```

```ruby
class Foo
  class << self
    def build = new     # Was reported as `Ruby::MethodBodyTypeMismatch`
  end
end
```

## Upgrade guide

Steep 2.2 requires RBS 4.3. See the [upgrade guide of RBS 4.3](https://github.com/ruby/rbs/wiki/Release-Note-4.3#upgrade-guide) too.

### More errors are reported in RBS files

**PRs**: [#2366](https://github.com/soutaro/steep/pull/2366), [#2325](https://github.com/soutaro/steep/pull/2325)

Steep 2.2 may report errors in your RBS files that Steep 2.1 missed.

`RBS::UnknownTypeName` is reported when a type name is hidden by another type in the same namespace. Use the absolute name, `::RBS::AST::Comment` in this example, to fix the error.

```rbs
module Parser
  class RBS
  end

  class Foo
    def comment: () -> RBS::AST::Comment    # `RBS` is `::Parser::RBS` here
  end
end
```

`RBS::DuplicatedMethodDefinition` is reported at each of the duplicated definitions. Steep 2.1 reported only one of them, and reported nothing in `steep check` with the default settings when a class has a method of an interface it includes and the interface is defined in another file. Delete one of the definitions, or the `include`, to fix the error.

```rbs
# sig/interface.rbs
interface _HasItems
  def items: () -> Array[Integer]
end

# sig/foo.rbs
class Foo
  include _HasItems

  attr_reader items: Array[Integer]    # RBS::DuplicatedMethodDefinition
end
```

### Types of method calls with `break`

**PR**: [#2360](https://github.com/soutaro/steep/pull/2360)

The type of a method call with a block that has `break` is a union type now. Code that uses the result may have new errors.

```ruby
result = [1, 2, 3].each { break }    # `Array[Integer]?`
result.size                          # Ruby::NoMethod
```

`Ruby::ImplicitBreakValueMismatch` is removed. Steep prints a warning when it is in your `Steepfile`. Delete it from the `Steepfile`, or use `Ruby::BreakTypeMismatch`, which is reported when the value of `break` is incompatible with the `@type break` annotation.

### `class` type in `class << self`

**PR**: [#2374](https://github.com/soutaro/steep/pull/2374)

The `class` type in `class << self` is the type of the class, not `Class`. A method that is declared to return `class` and returns `Class.new` is reported as `Ruby::MethodBodyTypeMismatch`.

### `--refork` option is removed

**PR**: [#2297](https://github.com/soutaro/steep/pull/2297)

The `--refork` option of `steep langserver` is removed, because the workers are forked by default. Delete the option from the settings of your editor if you have it.
