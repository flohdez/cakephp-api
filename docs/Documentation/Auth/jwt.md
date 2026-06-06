JWT
===

The plugin ships JWT support on top of `cakephp/authentication`. JWT covers two flows:

1. **Stateless authentication** — clients present `Authorization: Bearer <jwt>` on every request. The `Authentication.Jwt` authenticator (wired in `ApiInitializer`) validates the token and resolves the user.
2. **Token issuance** — `JwtLoginAction`, `JwtRefreshAction`, and `JwtSocialLoginAction` mint access + refresh tokens for clients to store.

Configuration
-------------

```php
// config/api.php
return [
    'Api' => [
        'Jwt' => [
            'enabled' => true,
            'AccessToken' => [
                'lifetime' => 600,                          // seconds (10 min)
                'secret'   => env('JWT_ACCESS_SECRET'),
            ],
            'RefreshToken' => [
                'lifetime' => 14 * 86400,                   // seconds (14 days)
                'secret'   => env('JWT_REFRESH_SECRET'),
            ],
        ],
    ],
];
```

Both secrets must be set when `enabled => true`. Use distinct values for access and refresh — leaking one shouldn't compromise the other. The signing algorithm is HS512 (HMAC + SHA-512).

The `Authentication.Jwt` authenticator added by `ApiInitializer` reads `Api.Jwt.AccessToken.secret`. If you need RS256 (asymmetric keys) or different claim handling, override `ApiInitializer::getAuthenticationService()`.

Refresh-token storage
---------------------

`JwtRefreshAction` validates refresh tokens against a `JwtRefreshTokens` table provided by `cakedc/users` (storing the JTI of each issued refresh token so it can be revoked server-side). Run that plugin's migrations to create the table.

Bundled actions
---------------

### JwtLoginAction

Mint an access + refresh token in exchange for username/password.

**Path** — typically registered at `POST /api/users/jwt_login` (or a route of your choice via `mapAction()`).

**Request**

```bash
curl -X POST -H 'Content-Type: application/json' \
  -d '{"username":"alex","password":"sekret"}' \
  https://myapi.com/api/users/jwt_login
```

**Response** (JSend)

```json
{
    "status": "success",
    "data": {
        "id": 42,
        "username": "alex",
        "email": "alex@example.com",
        "access_token": "eyJhbGciOiJIUzUxMiIs…",
        "refresh_token": "eyJhbGciOiJIUzUxMiIs…",
        "expires": "2024-06-06T10:18:39+00:00"
    }
}
```

The client stores both tokens. The access token goes in the `Authorization: Bearer …` header for every subsequent API call.

### JwtRefreshAction

Exchange a valid refresh token for a fresh access token.

**Path** — typically `POST /api/users/jwt_refresh`.

**Request**

```bash
curl -X POST \
  -H 'Authorization: Bearer <refresh-token>' \
  https://myapi.com/api/users/jwt_refresh
```

**Response**

```json
{
    "status": "success",
    "data": {
        "access_token": "eyJhbGciOiJIUzUxMiIs…",
        "expires": "2024-06-06T10:28:39+00:00"
    }
}
```

### JwtSocialLoginAction

Issues JWT tokens after a successful social-login flow (Facebook, Google, etc., handled by `cakedc/users`). Wire it the same way as `JwtLoginAction`.

Exposing the actions
--------------------

Create an `AuthService` in your app and register the actions in `initialize()`:

```php
namespace App\Service;

use CakeDC\Api\Service\Service as ApiService;
use CakeDC\Api\Service\Action\Auth\JwtLoginAction;
use CakeDC\Api\Service\Action\Auth\JwtRefreshAction;
use CakeDC\Api\Service\Action\Auth\JwtSocialLoginAction;

class AuthService extends ApiService
{
    public function initialize(): void
    {
        parent::initialize();
        $cors = ['mapCors' => true];

        $this->mapAction('jwt_login',        JwtLoginAction::class,        ['method' => ['POST']] + $cors);
        $this->mapAction('jwt_refresh',      JwtRefreshAction::class,      ['method' => ['POST']] + $cors);
        $this->mapAction('jwt_social_login', JwtSocialLoginAction::class,  ['method' => ['POST']] + $cors);
    }
}
```

Now `/api/auth/jwt_login`, `/api/auth/jwt_refresh`, and `/api/auth/jwt_social_login` are available.

### Permissions

These endpoints must be reachable **without** an existing JWT — otherwise login is impossible. Add a `bypassAuth` rule in `config/api_permissions.php`:

```php
['role' => '*', 'service' => 'auth', 'action' => '*', 'bypassAuth' => true],
```

Using the access token
----------------------

After login, every subsequent call includes the access token:

```bash
curl -H 'Authorization: Bearer eyJhbGciOiJIUzUxMiIs…' \
  https://myapi.com/api/blogs/1
```

If the token is missing or expired, the API returns:

```json
{"status": "error", "message": "Unauthenticated", "code": 401, "data": null}
```

At which point the client should call `jwt_refresh` (if it still has a valid refresh token) or send the user back through `jwt_login`.

Customizing the payload
-----------------------

Subclass `JwtLoginAction` to enrich claims (extra fields, scopes, etc.). The action uses the `JwtTokenTrait`, which exposes a `_buildAccessTokenClaims($user)` hook:

```php
namespace App\Service\Action\Auth;

use CakeDC\Api\Service\Action\Auth\JwtLoginAction as ApiJwtLoginAction;

class JwtLoginAction extends ApiJwtLoginAction
{
    protected function _buildAccessTokenClaims(array $user): array
    {
        $claims = parent::_buildAccessTokenClaims($user);
        $claims['scopes'] = $user['scopes'] ?? [];
        return $claims;
    }
}
```

Then map your subclass in `AuthService::initialize()` instead of the bundled one.
