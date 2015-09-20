# Configuration

GrapeTokenAuth provides many options to configure your authentication scheme.
Generally, you will want to configure GrapeTokenAuth before the grape APIs and
token authentication will be used. It is essential that, at minimum, mappings
are setup in the configuration and a secret is set. These options can be set via
a block as so:

```ruby

GrapeTokenAuth.configure |config|
  config.mappings = { user: User }
  config.secret = '1ddf793cb39f59ee4720b9b0cb513cb0d3ea2fecd312bd7251c77e15351356dc230b0cf0d364be8a6df8143767459717101640a5c5f1794cbfbd166347b9aa49'
end
```

**Note on Secret** : generate a unique secret using `rake secret` in a rails app
or via [these directions][secret].

Refer to the table below for configuration options:


| Configuration Key | Description | Default |
|---|---|---|
| `token_lifespan`                         | time span that GTA tokens are valid for                                                                                                                      | two weeks                                  |
| `batch_request_`<br>`buffer_throttle`          | timeframe in which a subsequent requests are considered "batch" requests                                                                                     | five seconds                               |
| `change_headers_on_each_request`         | whether new auth headers / tokens are created on each request                                                                                                | true                                       |
| `mappings`                               | scope to class mappings                                                                                                                                      | an empty a hash                            |
| `redirect_whitelist`                     | array of urls that are allowed to be redirected to after authentication requests                                                                             | nil                                        |
| `param_white_list`                       | hash where key is the scope and value is array of attributes that are <br> permitted to be set on a resource                                                 | nil                                        |
| `authentication_keys`                    | array of attributes that can be used to find a resource                                                                                                      | `[:email]`                                 |
| `omniauth_prefix`                        | url prefix where omniauth and related callbacks are mounted, this will <br> become the OmniAuth::config.path_prefix                                          | '/omniauth'                                |
| `ignore_default_`<br>`serialization_blacklist` | when set to true, the default serialization blacklist is not applied <br> only use this when you need to serialize an attribute that is in the default list  | false                                      |
| `additional_`<br>`serialization_blacklist`     | list of attributes that should be ignored when serializing an object                                                                                         | an empty Array                             |
| `from_address`                           | the "from" email for authentication emails                                                                                                                   | nil                                        |
| `default_url_options`                    | url hash for creating urls in auth emails, see [HTTP][build-method]                                                                                          | an empty hash                              |
| `mailer`                                 | Mailer class used to send emails                                                                                                                             | `SMTPMailer`                               |
| `default_password_reset_url`             | refault redirect url if not provided in password reset params                                                                                                | nil                                        |
| `smtp_configuration`                     | SMTP configuration hash for SMTP mailer, see [SMTP][smtp-mailer]                                                                                             | an empty hash                              |
| `secret`                                 | Random Hex String used to salt key generation                                                                                                                | nil                                        |
| `digest`                                 | default digest method, see [HMAC][hmac]                                                                                                                      | SHA256                                     |
| `messages`                               | message classes that are used to create emails, see [DEFAULT_MESSAGES][messages]                                                                             | `GrapeTokenAuth::Mail::DEFAULT_MESSAGES`   |



[build-method]: http://ruby-doc.org/stdlib-2.2.0/libdoc/uri/rdoc/URI/HTTP.html#build-method
[smtp-mailer]: http://ruby-doc.org/stdlib-2.2.0/libdoc/net/smtp/rdoc/Net/SMTP.html
[hmac]: http://ruby-doc.org/stdlib-2.2.0/libdoc/openssl/rdoc/OpenSSL/HMAC.html
[messages]: https://github.com/mcordell/grape_token_auth/blob/master/lib/grape_token_auth/mail/mail.rb#L7
[secret]: http://www.jamesbadger.ca/2012/12/18/generate-new-secret-token/
