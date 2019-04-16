### Install through Composer.

```
composer require luminee/watchdog  
```

### Add service provider in your project's config/app.php file:

```php
  'providers' => [
    // Other Providers

    Luminee\Watchdog\WatchdogServiceProvider::class,
  ],
```