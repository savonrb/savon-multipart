# Savon Multipart

[![CI](https://github.com/savonrb/savon-multipart/actions/workflows/ci.yml/badge.svg)](https://github.com/savonrb/savon-multipart/actions/workflows/ci.yml)
[![Gem Version](https://img.shields.io/gem/v/savon-multipart.svg)](https://rubygems.org/gems/savon-multipart)

Adds multipart support (SOAP with Attachments) to [Savon](https://github.com/savonrb/savon).

> **Note:** Savon handles multipart responses (SOAP with Attachments)
> itself since version 2.13.0. `response.attachments` works in Savon
> 2.13.0 and later, and in the Savon 3.0 release candidates, with no
> extra gem. The only thing this gem still adds is XOP/MTOM support: it
> replaces `xop:Include` references in the response XML with the
> base64-encoded attachment content.
>
> This gem requires Savon 2 and does not install with Savon 3. If you use
> Savon 3 and need XOP, see Savon's
> [Known limitations](https://github.com/savonrb/savon#known-limitations)
> and please open an issue on [Savon](https://github.com/savonrb/savon).

Installation
------------

Savon Multipart is available through [Rubygems](https://rubygems.org/gems/savon-multipart) and can be installed via:

```
$ gem install savon-multipart
```

Or in your `Gemfile`:

```ruby
gem 'savon-multipart', '~> 2.1'
```

Usage
------------

Just require the gem 'savon-multipart', '~> 2.1', which automatically requires 'savon' as well:

```
require 'savon-multipart'
```

## Ruby support

Savon Multipart requires Ruby >= 1.9.2.
