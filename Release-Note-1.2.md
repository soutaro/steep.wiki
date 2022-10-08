**Steep `1.2.0` is the latest version of Steep 1.2.**

Some of the highlights in Steep 1.2 are:

1. Support type checking block/proc self type binding ([#637](https://github.com/soutaro/steep/pull/637))
2. Better multiple assignment support ([#641](https://github.com/soutaro/steep/pull/641), [#630](https://github.com/soutaro/steep/pull/630))
3. `steep checkfile` command ([#650](https://github.com/soutaro/steep/pull/650))

You can install it with `$ gem install steep` or using bundler.

```
gem 'steep', '~> 1.2.0'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Support type checking block/proc self type binding

[RBS 2.7](https://github.com/ruby/rbs/wiki/Release-Note-2.7#self-type-bindings-in-procs-and-blocks) introduces new syntax that allows defining the type of `instance_eval` -- the `self` inside block is bound to another object. Steep 1.2 supports type checking method calls with *self-type-binding*.

<img width="889" alt="Type checking #instance_eval call" src="https://user-images.githubusercontent.com/139089/194706703-08364412-3738-4934-abdc-ab4a988233f5.png">

Note that blocks/procs with self-type-binding are incomaptible with blocks/procs without self-type-binding.

<img width="431" alt="Type error caused by self-type-binding" src="https://user-images.githubusercontent.com/139089/194706843-de2eb2b2-8524-40a9-9e70-96824236469a.png">

The `proc` in the example above has self-type-binding `[self: String]`, and it cannot be passed to `#yield_self` method where the required block is without self-type-binding.

## Better multiple assignment support

There are two improvements related to multiple assignments.

Multiple assignments in block parameters are now supported.

```ruby
# @type var hash: Hash[Symbol, [Integer, String]]
hash.each do |key, (number, string)|
  # number is Integer and string is String
end
```

Multiple assignment with union type right hand side can be supported. This happens typically with conditionals.

```ruby
x, y = test ? [1, "foo"] : [:symbol, nil]
```

The right hand side of the multiple assignment is a union type, `[Integer, String] | [Symbol, nil]`, and Steep 1.2 distributes the union over the tuples, `[Integer | Symbol, String?]`. The `x` and `y` local variables will have type of `Integer | Symbol` and `String?`.

## `steep checkfile` command

The new subcommand is to support integrations to editors, not based on LSP.

The editor will run the command on open files, Steep type checks given files, and editor will show the diagnostics on its buffers. Without some of the advanced features like completion, but easier to integrate.

See [the spec](https://hackmd.io/8oBsfmIjQGKRCOJnYdzbvg?view) for details.

## Upgrading

One note about upgrading to Steep 1.2 from 1.1.x is performance degrade. Unfortunately, 1.2.0 runs roughly two times slower than 1.1.1. I haven't found possible changes to improve the performance enough.

## Known issues

* Type narrowing with method calls on *case-when* has problems. Will be fixed in 1.3.