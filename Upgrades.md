# Upgrades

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