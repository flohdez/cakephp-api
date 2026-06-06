Authentication and Authorization
================================

> **Important** — in 10.x the plugin no longer ships its own authentication / authorization components. All auth flows through the standard `cakephp/authentication` and `cakephp/authorization` middlewares, with the plugin wiring them up in `CakeDC\Api\ApiInitializer`. The legacy `Api.Auth` config keys (`allow`, `authenticate`, `authorize`) are preserved for backwards compatibility but are not the operative layer.

Default policy
--------------

The shipped `config/api_permissions.php.default` grants **public access to everything**:

```php
return [
    'CakeDC/Auth.api_permissions' => [
        [
            'role'       => '*',
            'service'    => '*',
            'action'     => '*',
            'method'     => '*',
            'bypassAuth' => true,
        ],
    ],
];
```

Before going to production, copy this file to `config/api_permissions.php` and edit it to match your access policy.

Authentication
--------------

`ApiInitializer::getAuthenticationService()` builds an `Authentication\AuthenticationService` with:

| Identifier | Source |
| ---------- | ------ |
| `Authentication.JwtSubject` | JWT `sub` claim. |
| `Authentication.Password` (Orm) | `CakeDC/Users.Users` table, `active` finder. |
| `Authentication.Token` | `api_token` field on the Users table. |

| Authenticator | How it activates |
| ------------- | ---------------- |
| `Authentication.Session` | A user already in the `Auth` session key. |
| `CakeDC/Auth.Form` | A POST containing `username` + `password`. |
| `Authentication.Token` | `?token=...` query param. Pair with HTTPS in production. |
| `Authentication.Jwt` | `Authorization: Bearer <jwt>` header (HS512). Secret from `Api.Jwt.AccessToken.secret`. |

To customize, subclass `ApiInitializer` and point the `Api.Middleware.authentication.request` config key at your subclass — see [middleware.md](middleware.md).

Authorization
-------------

`ApiInitializer::getAuthorizationService()` returns an `AuthorizationService` with this resolver chain:

```
MapResolver
  └── ServerRequest → CollectionPolicy
                          └── RbacPolicy ── adapter: CakeDC\Api\Rbac\ApiRbac
OrmResolver
```

* `RbacPolicy` evaluates rules from `ApiRbac` against the current `ServerRequest`.
* `OrmResolver` is left in place so you can ship per-entity policies (e.g. `App\Policy\BlogPolicy`) for code-level `can()` checks inside actions.

Unauthorized failures are formatted by `CakeDC\Api\Middleware\UnauthorizedHandler\ApiExceptionHandler`, which renders them in the active renderer (JSend / JSON / XML) with the correct HTTP status (401 unauthenticated, 403 forbidden).

ApiRbac configuration
---------------------

`ApiRbac` reads:

| Setting | Default | Purpose |
| ------- | ------- | ------- |
| `autoload_config` | `'api_permissions'` | Config file loaded via `Configure::load(...)` to source permissions. |
| `role_field` | `'role'` | Field on the user identity used as the role. |
| `default_role` | `'user'` | Role used when the user is anonymous or has no `role`. |
| `permissions_provider_class` | `CakeDC\Auth\Rbac\Permissions\ApiConfigProvider` | Where rules come from. |
| `permissions` | `[]` | If non-empty, replaces `permissions_provider_class`. |

Permission rule schema
----------------------

Each rule is a key/value array. Rules are evaluated **top-down**; the first matching rule wins. If no rule matches, access is **denied**.

```php
[
    'role'       => 'admin',    // string, array, or '*'
    'service'    => 'blogs',    // service alias, array, or '*'
    'action'     => 'index',    // action name, array, or '*'
    'method'     => 'GET',      // HTTP verb, array, or '*'
    'version'    => 'v1',       // optional — only when useVersioning is on
    'allowed'    => true,       // bool | callable | Rule instance (default: true)
    'bypassAuth' => false,      // true ⇒ skip authentication entirely
],
```

* Wildcard `*` matches any value.
* Prefix a field with `*` (e.g. `*role => 'guest'`) to invert the match (NOT-equals).
* `allowed` can be a callable `function ($user, $role, $request): bool` for dynamic checks.
* `allowed` can be a `CakeDC\Auth\Rbac\Rules\Rule` subclass for reusable predicates (owner checks, etc.).
* `bypassAuth => true` makes the rule apply even when there's no identified user — useful for `/login`, `/register`, and other public-by-design endpoints.

Examples
--------

### Public read, authenticated write

```php
return [
    'CakeDC/Auth.api_permissions' => [
        ['role' => '*', 'service' => '*', 'action' => ['index', 'view'], 'method' => 'GET', 'bypassAuth' => true],

        // Auth-related endpoints must remain public
        ['role' => '*', 'service' => 'auth', 'action' => '*', 'bypassAuth' => true],

        // Everything else requires an authenticated user
        ['role' => '*', 'service' => '*', 'action' => '*', 'method' => '*'],
    ],
];
```

### Admin-only delete

```php
['role' => 'admin', 'service' => '*', 'action' => 'delete', 'method' => 'DELETE'],
['role' => '*',     'service' => '*', 'action' => 'delete', 'allowed' => false],
```

### Owner-based access

```php
use CakeDC\Auth\Rbac\Rules\Owner;

['role' => '*', 'service' => 'posts', 'action' => ['edit', 'delete'], 'allowed' => new Owner()],
```

`Owner` ships with `cakedc/auth` and validates that the authenticated user owns the requested record.

Tokens (Token authenticator)
----------------------------

The `Authentication.Token` authenticator reads `?token=<value>` and looks the value up in the `api_token` field of `CakeDC/Users.Users`. Issue a token per user by populating that field — typically via the Users plugin's profile flow or a custom action.

> Always require HTTPS when accepting tokens in the query string.

Bundled auth actions
--------------------

The plugin ships actions for login, registration, password reset, account validation, and social login. They are not wired up automatically — register them on your own service via `mapAction()`. See [Auth/actions.md](Auth/actions.md) for the catalog, payloads, and example responses.

JWT
---

JWT is enabled by setting `Api.Jwt.enabled` to `true` and configuring secrets. See [Auth/jwt.md](Auth/jwt.md) for the login / refresh flow and example responses.
