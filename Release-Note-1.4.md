Some of the highlights in Steep 1.4 are:

* Support RBS 3.0 ([#716](https://github.com/soutaro/steep/pull/716))
* Better completion for RBS
* Signature help in Ruby code

You can install it with `$ gem install steep --pre` or using Bundler.

```rb
gem 'steep', '~> 1.4.0'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Support RBS 3.0

Steep 1.4 works with RBS 3.0, which ships with two new language constructs.

```rbs
# `use` directive gives shorter names to a type name that is defined inside deep module nesting
use RBS::TypeName

# Class/module alias declaration allows defining a class/module that is an alias of another class/module
class LSP = LanguageServer::Protocol
```

See the [release note](https://github.com/ruby/rbs/wiki/Release-Note-3.0) for the details.

## Better completion for RBS

Steep 1.4 provides better completion for RBS types.

![rbs-completion](https://user-images.githubusercontent.com/139089/234193869-dd502c82-22ef-4c90-8104-1dfa41eece3b.gif)

It shows a list with the given name and inserts a relative type name based on current module-class nesting context.

## Signature help in Ruby code

Signature help pops up on typing `(` on method calls.

![signature-help](https://user-images.githubusercontent.com/139089/234200128-28ace0b1-f0c4-4486-86d9-9c786d27af9d.gif)

It shows the list of arguments and keywords to help typing actual arguments.