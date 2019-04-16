## Migrate
```php
php artisan watchdog:migrate
```
## Build the middleware

- Build a middleware extends `Luminee\Watchdog\Middleware\GateKeeper`
- Use `$this->check($request, $account_id)`
- Catch `\Exception` to handle denied request.
- Add your middleware into `App\Http\Kernel.php`
```php
    protected $middleware = [

        ...other middleware

        [YourMiddleware]::class,
    ];

```

- _If you want to use AccountLevel, please use `Luminee\Watchdog\Foundation\Level;`, then `$this->getSelfLevel($account_id)`_