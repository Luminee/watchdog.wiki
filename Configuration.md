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

### Set `Account` model and name field for display
```php
'account' => [

    'model' => 'App\Models\User\Account',

    'name' => 'nickname'

],
```

### Set super administrator role id
```php
'super_admin_id' => 1,
```