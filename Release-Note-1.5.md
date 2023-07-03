**This is a draft of the release note. Steep 1.5 is not released yet.**

Some of the highlights in Steep 1.5 are:

* *Go to type definition* feature ([#784](https://github.com/soutaro/steep/pull/784))
* Better flow-sensitive typing analysis ([#783](https://github.com/soutaro/steep/issues/783))
* Completion in RBS inside Ruby comments ([#818](https://github.com/soutaro/steep/pull/818))

You can install it with `$ gem install steep` or using Bundler.

```rb
gem 'steep', require: false
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## *Go to type definition* feature

*Go to type definition* is implemented, that allows you to jump to the RBS definition of the type of the node.

{{{insert gif here}}}

You don't have to input the name of the type of an expression, but just click from the menu.

## Better flow-sensitive typing analysis



## Completion in RBS inside Ruby comments


## Ruby diagnostics changes