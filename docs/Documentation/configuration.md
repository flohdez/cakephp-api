Configuration
=============

All plugin configuration lives under the `Api.*` namespace in CakePHP `Configure`. Defaults are loaded from the plugin's own `config/api.php` when you call `addPlugin('CakeDC/Api', ['bootstrap' => true])`. Any keys you set in your application's `config/api.php` (and merge in) override these defaults.

Top-level keys
--------------

| Key | Default | Purpose |
| --- | ------- | ------- |
| `Api.ServiceFallback` | `\CakeDC\Api\Service\FallbackService` | Service class used when no explicit class exists for the requested resource. Provides full CRUD over any ORM Table. |
| `Api.renderer` | `CakeDC/Api.JSend` | Default renderer alias. See [renderers.md](renderers.md). |
| `Api.parser` | `CakeDC/Api.Form` | Default request parser. Converts the HTTP request into action input. See [parsers.md](parsers.md). |
| `Api.routesInflectorMethod` | `false` | `underscore`, `dasherize`, or `false`. Controls how action names are inflected into URLs. |
| `Api.useVersioning` | `false` | Enable URL versioning (`/api/v1/...`). |
| `Api.versionPrefix` | `'v'` | Regex prefix used to match the version segment. Matches `^v\d+$` with the default. |
| `Api.serviceLookupPlugins` | `null` | Additional plugin namespaces searched when locating Service classes (e.g. `['App', 'MyPlugin']`). |
| `Api.lookupMode` | `'underscore'` | Service name inflection used in URL → class resolution. |
| `Api.Auth` | see below | Default Auth permission strategy applied when no per-action override exists. |
| `Api.Jwt` | see below | JWT access/refresh token configuration. |
| `Api.Middleware` | see below | Declarative middleware chain applied to the `/api` route scope. |
| `Api.Service` | see below | Per-service / per-action options cascade (Auth, Extension, etc.). |
| `Api.Log` | `['className' => 'File', 'scopes' => ['api'], 'levels' => ['error', 'info'], 'file' => 'api.log']` | Used by the `LogExtension`. |
| `Api.Flysystem` | `['expire' => '+1 day']` | Cache lifetime for the `FlysystemRenderer`. |

Service / Action config cascade
-------------------------------

`Api.Service` is the most important section. It defines a hierarchical, mergeable tree of per-service and per-action options (Auth, Extensions, custom flags). Resolution order, from most generic to most specific:

1. `Api.Service.default.options` — service-level defaults for every service.
2. `Api.Service.default.Action.default` — action-level defaults for every action of every service.
3. `Api.Service.default.Action.<ActionName>` — defaults for one action type across all services (e.g. `Index`).
4. `Api.Service.<service>.options` — overrides for a specific service.
5. `Api.Service.<service>.Action.default` — overrides for every action of a specific service.
6. `Api.Service.<service>.Action.<ActionName>` — overrides for one action of one service.

When versioning is enabled, the version is interleaved between `default`/service name and the rest:

* `Api.Service.<version>.default.Action.default`
* `Api.Service.<version>.<service>.Action.<ActionName>`

Each level deep-merges into the previous, so per-action settings only need to specify what they override.

### Default Service tree (shipped)

```php
'Service' => [
    'default' => [
        'options' => [],
        'Action' => [
            'default' => [
                'Auth' => [
                    'allow' => '*',
                    'authorize'    => ['CakeDC/Api.Crud' => []],
                    'authenticate' => ['CakeDC/Api.Token' => ['require_ssl' => false]],
                ],
                'Extension' => [
                    'CakeDC/Api.Cors',
                    'CakeDC/Api.Sort',
                    'CakeDC/Api.CrudHateoas',
                    'CakeDC/Api.CrudRelations',
                ],
            ],
            'Index' => [
                'Extension' => ['CakeDC/Api.Paginate'],
            ],
        ],
    ],
],
```

The `Auth` block shown here is preserved for backwards-compatible config — actual auth in 10.x is handled by the `authentication` / `apiAuthorize` / `apiAuthorizeRequest` middlewares and the RBAC permissions file. See [auth.md](auth.md).

### Per-service override example

```php
'Service' => [
    'articles' => [
        'options' => ['table' => 'BlogArticles'],
        'Action' => [
            'default' => [
                'Extension' => [
                    'CakeDC/Api.Cors',
                    'CakeDC/Api.CrudHateoas',
                    // omit Sort and CrudRelations for this service only
                ],
            ],
            'Index' => [
                'Extension' => [
                    'CakeDC/Api.CursorPaginate', // use cursor pagination instead of offset
                ],
            ],
        ],
    ],
],
```

Middleware section
------------------

`Api.Middleware` is a declarative map of `alias => instantiation spec`. Each entry supports:

| Key | Required | Meaning |
| --- | -------- | ------- |
| `class` | yes | Fully-qualified middleware class. |
| `request` | no | Class instantiated *before* the middleware. Its return (or the result of `method` on it) is passed as the first constructor argument. Used to inject `ApiInitializer` for the Authentication/Authorization middlewares. |
| `method` | no | Method to invoke on the `request` instance (e.g. `getAuthenticationService`). |
| `params` | no | Array passed as the second/final constructor argument. |

The default chain is documented in [middleware.md](middleware.md).

JWT section
-----------

```php
'Jwt' => [
    'enabled' => false,
    'AccessToken'  => ['lifetime' => 600,        'secret' => ''],
    'RefreshToken' => ['lifetime' => 14 * 86400, 'secret' => ''],
],
```

Lifetimes are in seconds. Secrets are required when `enabled => true`. See [Auth/jwt.md](Auth/jwt.md).

Log section
-----------

Used by the optional `LogExtension`:

```php
'Log' => [
    'className' => 'File',
    'scopes'    => ['api'],
    'levels'    => ['error', 'info'],
    'file'      => 'api.log',
],
```

Loaded as a CakePHP Log scope at boot — `Log::write('info', ..., ['scope' => 'api'])` writes to `logs/api.log`.

Flysystem section
-----------------

```php
'Flysystem' => [
    'expire' => '+1 day',
],
```

The `FlysystemRenderer` reads this when generating `Cache-Control` / `Expires` headers for streamed files. See [renderers.md](renderers.md).

RBAC permissions file
---------------------

RBAC rules live in a **separate** file, `config/api_permissions.php` (copied from the plugin's `config/api_permissions.php.default`). The plugin loads this via `Configure::load('api_permissions', 'default')` when `ApiRbac` is invoked. See [auth.md](auth.md) for the rule schema.
