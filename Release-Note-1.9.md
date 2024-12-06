# WIP

Some of the highlights in Steep 1.9 are:

* Steepfile DSL update
* IDE type checking experience improvement
* `steep check` command overhaul
* `implicitly-returns-nil` support 
* Automatic `rbs collection install` on start up
* ...

You can install it with `$ gem install steep` or using Bundler.

```rb
gem 'steep', require: false, '~> 1.9.0'
```

See the [CHANGELOG](https://github.com/soutaro/steep/blob/master/CHANGELOG.md) for the details.

## Steepfile DSL update

**PRs**: [#1308](https://github.com/soutaro/steep/pull/1308)

New `group` construct is introduced under `target`s for better organization of the Ruby code in your project.

```ruby
target :app do
  group :models do
    check "app/models"
    signature "sig/app/models"
  end

  group :controllers do
    check "app/controllers"
    signature "sig/app/controllers"
  end

  check "app"
  signature "sig/app"
end

target :test do
  unreferenced!

  check "test"
  signature "sig/test"
end
```

A Ruby code or RBS file belongs to a `target` or `group`. This is changed from Steep 1.8, where a Ruby code belongs to a `target` but a RBS file can belong to several `target`s.

If multiple targets/groups covers the file, the first one owns the file. So the `app/model/person.rb` will belong to `app.models` group, and `app/concerns/person_helper.rb` will belong to `app` target.

Targets and groups are different that targets can have their own library configurations.

Another DSL to mention is `unreferenced!` method. This tells the classes in the target cannot be referenced from other targets. This helps analyzing the dependencies between classes/modules/targets. You may want to use the method in targets for tests.

Targets and groups are used to define LSP experience and in commandline options.

## IDE type checking experience

**PRs**: [#1308](https://github.com/soutaro/steep/pull/1308), 

## New diagnostics

