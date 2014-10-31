Constants are variable which are constant throughout PHP. They can be defined once. Examples are WordPress' own `DB_NAME` or `WP_DEBUG`

### Project settings

`TP_PROJECT`

Defines the project name. This constant is only used you're using a custom environment configuration file.

### Environment settings

`TP_ENV`

Defines which environment we're in. This is defined in a special environment config file, called wp-config-env.php. This contains either _develop_, _release_ or _master_, depending on the Git branche the environment is linked to.

The environment variable handles how e-mail is sent, if the website can be indexed or not and if placeholder images will be shown.

`TP_DEV_MAIL`

Contains the e-mail address to which e-mail will be sent in the _develop_ environment. In staging (_release_) environments, the e-mail will be sent to the e-mail address set in WordPress admin.