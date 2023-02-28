**Development releases of Steep 1.4 is available for testing.**

Some of the highlights in Steep 1.4 are:

* Support RBS 3.0 ([#716](https://github.com/soutaro/steep/pull/716))
* Better completion for RBS types (WIP)
* Implement *Go to type definition* feature (WIP)

You can install it with `$ gem install steep --pre` or using Bundler.

```rb
gem 'steep', '~> 1.4.0.dev'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Support RBS 3.0

Steep 1.4 works with RBS 3.0, which ships with two new language constructs.

```
# `use` directive gives shorter names to a type name that is defined inside deep module nesting
use RBS::TypeName

# Class/module alias declaration allows defining a class/module that is an alias of another class/module
class LSP = LanguageServer::Protocol
```

See the [release note](https://github.com/ruby/rbs/wiki/Release-Note-3.0) for the details.