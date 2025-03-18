Some of the highlights in Steep 1.10 are:

* Experimental `--refork` option ([#1492](https://github.com/soutaro/steep/pull/1492))
* Deprecation warnings ([#1513](https://github.com/soutaro/steep/pull/1513), [#1518](https://github.com/soutaro/steep/pull/1518))
* Type narrowing union types via return type of method call ([#1497](https://github.com/soutaro/steep/pull/1497))
* Strict record and tuple subtyping ([#1460](https://github.com/soutaro/steep/pull/1460))

You can install it with `$ gem install steep --pre` or using Bundler.

```rb
gem 'steep', require: false, '~> 1.10.0.dev'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Experimental `--refork` option

**PR**: [#1492](https://github.com/soutaro/steep/pull/1492)

*Reforking* is implemented to reduce the memory usage on language server.

It forks the type check workers from the first type check worker, not from the main process, after type checking. We can assume the first type check worker is *hot* that type definitions and other data is already constructed by the first type checking, which would result in reducing memory footprint by utilizing copy-on-write more effectively.

## Deprecation warnings

**PRs*: [#1513](https://github.com/soutaro/steep/pull/1513), [#1518](https://github.com/soutaro/steep/pull/1518)

`%a{deprecated}` (and `%a{steep:deprecated}`) annotation are supported in Steep.

![____________________________2025-03-05_13 40 32](https://github.com/user-attachments/assets/884f5ba4-44b5-42ec-8ecc-a4a31edc6532)

You can use the annotation to help smooth migration from the old API to the new API.

## New diagnostics

* [Ruby::DeprecatedReference](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::DeprecatedReference)
* [Ruby::MethodDefinitionInUndeclaredModule](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::MethodDefinitionInUndeclaredModule)
* [Ruby::UndeclaredMethodDefinition](https://github.com/soutaro/steep/blob/master/manual/ruby-diagnostics.md#Ruby::UndeclaredMethodDefinition)

