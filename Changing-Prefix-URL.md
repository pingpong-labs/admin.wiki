# Changing Prefix URL

> This feature is come since version = `2.0.7`.

By default admin prefix URL is `admin`. If you want to change the prefix URL. You can publish the configuration file of this package and change the prefix URL by updating `prefix` value in that file.

```php
// File: config/admin.php
return [
    'prefix' => 'dashboard'
];
```