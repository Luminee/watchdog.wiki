If you need ignore some route, you can

### Publish the `watchdog.php` to config folder

```
php artisan vendor:publish
```

## Configuration

### Setting your ignore route

```php
'ignore_route' => [
        '/api/auth/login'
    ],
```