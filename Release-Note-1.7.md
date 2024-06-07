Some of the highlights in Steep 1.7 are:

* Ignore diagnostics by `steep:ignore` comment ([#1034](https://github.com/soutaro/steep/pull/1034))
* Untyped argument type ([#1101](https://github.com/soutaro/steep/pull/1101))
* Rake tasks ([#995](https://github.com/soutaro/steep/pull/995), [#1156](https://github.com/soutaro/steep/pull/1156))
* Delete unnecessary files from gem package ([#962](https://github.com/soutaro/steep/pull/962), [#1144](https://github.com/soutaro/steep/pull/1144))

You can install it with `$ gem install steep` or using Bundler.

```rb
gem 'steep', require: false, '~> 1.7.0'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Ignore diagnostics by `steep:ignore` comment

[#1034](https://github.com/soutaro/steep/pull/1034) implements `steep:ignore` comments that hides diagnostics reported by Steep. It comes with three variants:

* `steep:ignore` ignores any diagnostic reported at the line
* `steep:ignore DIAGNOSTIC` ignores specific diagnostics at the line
* `steep:ignore:start` and `steep:ignore:end` ignores diagnostics at a range of lines

```rb
# steep:ignore:start

foo()      # NoMethod is detected, but ignored
bar()      # NoMethod is detected, but ignored

# steep:ignore:end


foo() # steep:ignore
foo() # steep:ignore NoMethod
```

## Untyped argument type

[RBS 3.5](https://github.com/ruby/rbs/wiki/Release-Note-3.5#untyped-function-parameters) introduced a new syntax to define a method/block/proc to accept *any arguments*, without type checking. [#1101](https://github.com/soutaro/steep/pull/1101) is to support the feature.

```rbs
class Foo
  # The dynamic method accepts any arguments, including block
  def dynamic: (?) -> void

  # The block parameters can be *untyped*
  def dynamic_block: () { (?) -> void } -> void
end

# The proc type can has *untyped* params too
type dynamic_proc = ^(?) -> void
```

## Rake tasks

Steep 1.7 ships with rake tasks ([#995](https://github.com/soutaro/steep/pull/995), [#1156](https://github.com/soutaro/steep/pull/1156)).

Add the following lines to `Rakefile`, and run `rake steep` to type check your project.

```rb
require "steep/rake_task"
Steep::RakeTask.new do |t|
  t.check.severity_level = :error
  t.watch.verbose
end
```

## Delete unnecessary files from gem package

[We deleted `sig` folder from the gem package](https://github.com/soutaro/steep/pull/1155) that contains RBS type definition of Steep itself. We usually don't need them, because Steep is not a library. (You can `require` some files technically, but no one assumes it makes some sense...)

We also deleted `Gemfile`, `Gemfile.lock`, and [test scripts]([#962](https://github.com/soutaro/steep/pull/962)). It would silence some vulnerability scanners.