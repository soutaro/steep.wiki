Some of the highlights in Steep 1.10 are:

* Experimental `--refork` option
* Deprecation warnings 
* Type narrowing union types via return type of method call ([#1497](https://github.com/soutaro/steep/pull/1497))
* Strict record and tuple subtyping ([#1460](https://github.com/soutaro/steep/pull/1460))

You can install it with `$ gem install steep --pre` or using Bundler.

```rb
gem 'steep', require: false, '~> 1.10.0.dev'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## ...

## New diagnostics

* [Ruby::DeprecatredReference](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::DeprecatredReference)
* [Ruby::MethodDefinitionInUndeclaredModule](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::MethodDefinitionInUndeclaredModule)
* [Ruby::UndeclaredMethodDefinition](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::UndeclaredMethodDefinition)

