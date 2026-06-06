Middleware
==========

The plugin runs as a PSR-7 middleware chain mounted on the `/api` route scope. The chain is declared as configuration (`Api.Middleware` in `config/api.php`) and instantiated by `CakeDC\Api\Plugin::routes()`.

Default chain
-------------

In dispatch order:

| Alias | Class | Purpose |
| ----- | ----- | ------- |
| `container` *(opt-in)* | `CakeDC\Api\Middleware\ContainerInjectorMiddleware` | Adds the DI container as a request attribute. Register from `Application::middleware()`. See [di.md](di.md). |
| `bodyParser` | `Cake\Http\Middleware\BodyParserMiddleware` | Decodes JSON / form / XML request bodies. |
| `authentication` | `Authentication\Middleware\AuthenticationMiddleware` | Runs the identifiers/authenticators defined by `ApiInitializer::getAuthenticationService()` (Session, Form, Token, JWT). |
| `apiParser` | `CakeDC\Api\Middleware\ParseApiRequestMiddleware` | Matches the URL against `Api.prefix` (`api`) and optional versioning, resolves the Service class through `ServiceLocator`, and stores it as the `service` request attribute. |
| `apiAuthorize` | `Authorization\Middleware\AuthorizationMiddleware` | Installs the authorization service from `ApiInitializer::getAuthorizationService()`. Unauthorized exceptions are formatted by `CakeDC/Api.ApiException` (`CakeDC\Api\Middleware\UnauthorizedHandler\ApiExceptionHandler`). |
| `apiAuthorizeRequest` | `Authorization\Middleware\RequestAuthorizationMiddleware` | Enforces that the request itself has been authorized (against `ApiRbac`). |
| `apiProcessor` | `CakeDC\Api\Middleware\ProcessApiRequestMiddleware` | Dispatches the matched Action through its lifecycle and renders the `Result`. |

`config/api.php` (excerpt):

```php
'Middleware' => [
    'authentication' => [
        'class'   => AuthenticationMiddleware::class,
        'request' => CakeDC\Api\ApiInitializer::class,
        'method'  => 'getAuthenticationService',
    ],
    'bodyParser' => ['class' => BodyParserMiddleware::class],
    'apiParser'  => ['class' => ParseApiRequestMiddleware::class],
    'apiAuthorize' => [
        'class'   => AuthorizationMiddleware::class,
        'request' => ApiInitializer::class,
        'params'  => ['unauthorizedHandler' => 'CakeDC/Api.ApiException'],
    ],
    'apiAuthorizeRequest' => ['class' => RequestAuthorizationMiddleware::class],
    'apiProcessor' => ['class' => ProcessApiRequestMiddleware::class],
],
```

Each entry is a declarative spec:

| Key | Required | Meaning |
| --- | -------- | ------- |
| `class` | yes | Middleware class to instantiate. |
| `request` | no | Class to instantiate *first*. The middleware constructor receives its return value (or the result of `method` on it). |
| `method` | no | Method called on the `request` instance (e.g. `getAuthenticationService`). |
| `params` | no | Array passed as the (final) constructor argument. |

`Plugin::routes()` iterates this list, builds each middleware, and registers it on the `/api` `RouteBuilder`. Add a new middleware by adding a new entry; no PHP changes required.

Request lifecycle attributes
----------------------------

Each middleware reads/sets standard request attributes:

| Attribute | Set by | Read by |
| --------- | ------ | ------- |
| `container` | `ContainerInjectorMiddleware` | `ParseApiRequestMiddleware` (for DI-aware Service/Action construction). |
| `service` | `ParseApiRequestMiddleware` | `ProcessApiRequestMiddleware`, `ApiExceptionHandler`. |
| `identity` | `AuthenticationMiddleware` | `AuthorizationMiddleware`, `AuthenticationExtension`, action code. |
| `authorization` | `AuthorizationMiddleware` | `RequestAuthorizationMiddleware`. |

Authentication
--------------

`ApiInitializer::getAuthenticationService()` configures:

* **Identifiers** — `Authentication.JwtSubject`, `Authentication.Password` (resolved against `CakeDC/Users.Users` with the `active` finder), `Authentication.Token` (`api_token` field).
* **Authenticators** — `Authentication.Session`, `CakeDC/Auth.Form`, `Authentication.Token` (query param `token`), `Authentication.Jwt` (HS512, header `Authorization: Bearer ...`).

To customize, register a subclass of `ApiInitializer` and reference it from the `Api.Middleware.authentication.request` key:

```php
'authentication' => [
    'class'   => AuthenticationMiddleware::class,
    'request' => \App\Api\MyApiInitializer::class,
    'method'  => 'getAuthenticationService',
],
```

Authorization
-------------

`ApiInitializer::getAuthorizationService()` returns an `AuthorizationService` with this resolver chain:

```
MapResolver
  └── ServerRequest → CollectionPolicy
                          └── RbacPolicy (adapter: CakeDC\Api\Rbac\ApiRbac)
OrmResolver (for entity policy classes)
```

Failures are rendered by `CakeDC\Api\Middleware\UnauthorizedHandler\ApiExceptionHandler`, which:

* sets status 403 + a generic message for `ForbiddenException`,
* sets status 401 otherwise,
* and calls `$service->respond()` to format the error in the configured renderer (so JSend / JSON / XML clients receive a consistent shape).

See [auth.md](auth.md) for the RBAC rule schema and the permissions file.

Overriding the chain
--------------------

To swap or add middleware, override the `Api.Middleware` key in your application's config:

```php
// config/api.php
return [
    'Api' => [
        'Middleware' => [
            'rateLimit' => ['class' => \App\Middleware\RateLimitMiddleware::class],
            'authentication' => [/* ... */],
            'bodyParser'     => ['class' => BodyParserMiddleware::class],
            'apiParser'      => ['class' => ParseApiRequestMiddleware::class],
            // ...
        ],
    ],
];
```

Middlewares are applied in array order. To override only a single entry without retyping the rest, place your override in a separate file (e.g. `config/api_middleware.php`) and merge it via `Api.config` — see [installation.md](installation.md).
