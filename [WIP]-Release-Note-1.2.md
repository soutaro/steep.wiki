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

TBA

## Better multiple assignment support

TBA

## `steep checkfile` command

TBA

## Upgrading

One note about upgrading to Steep 1.2 from 1.1.x is performance degrade. Unfortunately, 1.2.0 runs roughly two times slower than 1.1.1. I haven't found possible changes to improve the performance enough.

## Known issues

* Type narrowing with method calls on *case-when* has problems. Will be fixed in 1.3.