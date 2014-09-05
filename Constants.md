Constants are variable which are constant throughout PHP. They can be defined once. Examples are WordPress' own `DB_NAME` or `WP_DEBUG`

### Project settings

`TP_PROJECT`

Defines the project name. This constant is only used you're using a custom environment configuration file.

### Environment settings

`TP_ENV`

Defines which environment we're in. This is defined in a special environment config file, called wp-config-env.php. This contains either _develop_, _release_ or _master_, depending on the Git branche the environment is linked to.

The environment variable handles how e-mail is sent, if the website can be indexed or not and if placeholder images will be shown.

`TP_NOINDEX`

Use this to override `TP_ENV`. Whenever this is set to `true`, the website will not be indexed.

`TP_DEV_MAIL`

Contains the e-mail address to which e-mail will be sent in the _develop_ environment. In staging (_release_) environments, the e-mail will be sent to the e-mail address set in WordPress admin.

### SMTP
These settings can be used to setup e-mail through SMTP. They should be defined in `wp-config.php`.

`TP_SMTP`

If set to `true`, will try to use SMTP.

`TP_SMTP_FROM`

The 'from' e-mailaddress which will be sent from (will not always be recognized).

`TP_SMTP_FROM_NAME`

The 'from' name which the e-mail will be sent from.

`TP_SMTP_HOST`

The hostname of the SMTP server. Example: `smtp.gmail.com`.

`TP_SMTP_SECURE`

Type of security that will be used. Example: tls.

`TP_SMTP_PORT`

The port which will be sent through. Example: 587.

`TP_SMTP_AUTH`

Whether to use authentication or not. Can either be `true` or `false`.

`TP_SMTP_USERNAME`

The username to authenticate with.

`TP_SMTP_PASSWORD`

The password to authenticate with.