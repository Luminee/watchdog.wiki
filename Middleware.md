## Use the middleware

### append the middleware to the `Kernel.php`: 

```php
    protected $middleware = [

        ...other middleware

        \Luminee\Watchdog\Middleware\GateWatcherMiddleware::class,
    ];

```