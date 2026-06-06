Installation
============

Requirements
------------

* CakePHP 5.0+
* PHP 8.1+
* [cakedc/users](https://github.com/CakeDC/users) ^12.0

The plugin depends transitively on `cakephp/authentication` and `cakephp/authorization`. Those plugins must also be loaded in your application — see [auth.md](auth.md) for the middleware wiring.

Install via Composer
--------------------

```bash
composer require cakedc/cakephp-api
```

Load the plugin
---------------

In your `src/Application.php`:

```php
public function bootstrap(): void
{
    parent::bootstrap();

    $this->addPlugin('CakeDC/Users');
    $this->addPlugin('Authentication');
    $this->addPlugin('Authorization');
    $this->addPlugin('CakeDC/Api', ['bootstrap' => true, 'routes' => true]);
}
```

The `bootstrap => true` flag loads the plugin's default `config/api.php` into the `Api.*` config namespace. The `routes => true` flag mounts the `/api` route scope and registers the API middleware chain (see [middleware.md](middleware.md)).

Override configuration
----------------------

The default `config/api.php` shipped with the plugin is loaded automatically when `bootstrap => true`. To override values, define a config array in your application and merge it after the plugin loads:

```php
// config/api.php (your application copy)
return [
    'Api' => [
        'renderer' => 'CakeDC/Api.Json',
        'useVersioning' => true,
        'Jwt' => [
            'enabled' => true,
            'AccessToken' => ['secret' => env('JWT_ACCESS_SECRET')],
            'RefreshToken' => ['secret' => env('JWT_REFRESH_SECRET')],
        ],
    ],
];
```

Then load it from `Application::bootstrap()` *after* `addPlugin('CakeDC/Api', ...)`:

```php
Configure::load('api', 'default', true); // last arg = merge
```

You can also supply multiple override files by setting `Api.config` before adding the plugin:

```php
Configure::write('Api.config', ['api' => true, 'api_middleware' => true]);
$this->addPlugin('CakeDC/Api', ['bootstrap' => true, 'routes' => true]);
```

Each entry maps a config file name to its merge flag (`true` = merge, `false` = overwrite).

Dependency Injection middleware
-------------------------------

If your Services or Actions take constructor-injected dependencies, register the container injector in `Application::middleware()`:

```php
use CakeDC\Api\Middleware\ContainerInjectorMiddleware;

public function middleware(MiddlewareQueue $middleware): MiddlewareQueue
{
    return $middleware
        // ...
        ->add(new ContainerInjectorMiddleware($this->getContainer()));
}
```

See [di.md](di.md) for details on how the container is propagated to services and actions.

Authentication and Authorization
--------------------------------

Auth is delegated to `cakephp/authentication` and `cakephp/authorization`. The plugin ships `CakeDC\Api\ApiInitializer` which wires the authentication identifiers/authenticators (Session, Form, Token, JWT) and the authorization resolver chain (`ApiRbac`).

To enable RBAC, copy the default permissions template into your app:

```bash
cp vendor/cakedc/cakephp-api/config/api_permissions.php.default config/api_permissions.php
```

> **Warning** — the shipped default grants **public access to every service and action** (`bypassAuth => true`). Edit `config/api_permissions.php` to restrict access before deploying. See [auth.md](auth.md) for the permission rule syntax.

Verifying the install
---------------------

After installation, the plugin exposes:

* `GET /api/list` — list of all auto-discovered services (tables).
* `GET /api/describe/{service}` — schema and metadata for one service.
* `GET /api/{table}` — auto-CRUD index for any ORM table (via `FallbackService`).

If you receive a 404 for `/api/...` routes, confirm `routes => true` is set on `addPlugin('CakeDC/Api', ...)` and that no middleware earlier in your stack short-circuits the request.
