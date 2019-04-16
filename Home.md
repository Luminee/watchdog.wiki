# Welcome to the Watchdog!

_It is authorization manage base on database, through account-role-power._

 - You should migrate the tables to database.
 - Bind routes with operations in power table.
 - Manage the role and account on your website.

## Installation

1. `composer require luminee/watchdog`
2. update `config/app.php`: 
  ```php
  'providers' => [
      // 其他服务提供器

      Luminee\Watchdog\WatchdogServiceProvider::class,
   ],
  ```
3. publish the config: `php artisan vendor:publish`

## Configuration
- update `config/watchdog.php` file

## Usage
1. `php artisan watchdog:migrate` to migrate watchdog tables.
2. Build a middleware extends `Luminee\Watchdog\Middleware\GateKeeper`, then `$this->check($request, $account_id)`
3. Please catch `\Exception` to handle denied request. 
3. If you want to use AccountLevel, please `use Luminee\Watchdog\Foundation\Level;`, then `$this->getSelfLevel($account_id)`

## Enjoy this!
 