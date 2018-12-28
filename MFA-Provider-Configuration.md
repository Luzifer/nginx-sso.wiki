Each provider supporting MFA does have some kind of configuration for the MFA providers. As there are multiple MFA providers the configuration sadly isn't that simple and needs to have the following format:

```yaml
provider: <provider name>
attributes:
  <mapping of attributes>
```

## Duo

This provider needs a configuration to function correctly:

```yaml
mfa:
  duo:
    # Get your ikey / skey / host from  https://duo.com/docs/duoweb#first-steps
    ikey: "<IKEY>"
    skey: "<SKEY>"
    host: "<API HOST>"
    user_agent: "nginx-sso"
```

The corresponding expected MFA configuration is as following:

```yaml
provider: duo
```

## Google Authenticator / TOTP (`google`)

The provider name here is `google` while the only supported argument at the moment is `secret`. The secret is what you need to provide to your users for them to add the config to their authenticator. (It MUST be base32 encoded!)

Here is an example of the URI to provide in a QRCode:

```yaml
provider: google
attributes:
  secret: MZXW6YTBOIFA
```

`otpauth://totp/Example:myusername?secret=myverysecretsecret` ([Docs](https://github.com/google/google-authenticator/wiki/Key-Uri-Format))

## Yubikey (`yubikey`)

This provider needs a configuration to function correctly:

```yaml
mfa:
  yubikey:
    # Get your client / secret from https://upgrade.yubico.com/getapikey/
    client_id: "12345"
    secret_key: "foobar"
```

The corresponding expected MFA configuration is as following:

```yaml
provider: yubikey
attributes:
  device: ccccccfcvuul
```