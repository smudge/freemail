# Freemail [![Test](https://github.com/smudge/freemail/actions/workflows/test.yml/badge.svg)](https://github.com/smudge/freemail/actions/workflows/test.yml) [![RubyGems downloads](https://img.shields.io/gem/dt/freemail.svg)](https://rubygems.org/gems/freemail)

A Ruby library for identifying free and disposable email domains.

Originally based on the npm [freemail](https://github.com/willwhite/freemail) module, this library regularly synchronizes domain lists from:

- [freemail](https://github.com/willwhite/freemail) — free email domains.
- [disposable-email-domains](https://github.com/tompec/disposable-email-domains) — disposable email domains.

Local adjustments preserve compatibility and address inaccuracies.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'freemail', require: false
```

And then execute:

    $ bundle

## Usage

### Basic usage

```ruby
require 'freemail'

Freemail.free?('howard@gmail.com')
# true
Freemail.free?('george@mailinater.com')
# false
Freemail.disposable?('howard@gmail.com')
# false
Freemail.disposable?('george@mailinater.com')
# true
```

### API for custom domains

```ruby
require 'freemail'

email = 'example@superlocalfreeemail.com'

Freemail.free?(email)
# false

Freemail.add_free_domains('superlocalfreeemail.com')
# or by Array
Freemail.add_free_domains(['superlocalfreeemail.com'])

Freemail.free?(email)
# true
```


## Development

After checking out the repo, run `bin/setup` to install dependencies. Then, run `rake spec` to run the tests. You can also run `bin/console` for an interactive prompt that will allow you to experiment.

To install this gem onto your local machine, run `bundle exec rake install`, or specify a path option in your gemfile:

```ruby
gem 'freemail', path: '../path/to/your/copy'
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/smudge/freemail.

## License

The gem is available as open source under the terms of the [MIT License](http://opensource.org/licenses/MIT).
