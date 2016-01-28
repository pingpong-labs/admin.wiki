# Upgrades

### To 2.0.7

In your published config file, add a new `prefix` config key and set the value to `admin`. See [this example](https://github.com/pingpong-labs/admin/blob/master/src/config/config.php#L4) for more information.

```php
// File: config/admin.php
return [
  'prefix' => 'admin',
]
```

### To 2.0.1

- Publish new language files from this package by running this following command.
```
php artisan vendor:publish --tag="lang" --provider="Pingpong\Admin\AdminServiceProvider"
```
- Added this new config keys to your published config files from this package.
```php
// file: config/admin.php
    'views' => [
        'layout' => 'admin::layouts.master',
        'post' => 'admin::article'
    ],
```