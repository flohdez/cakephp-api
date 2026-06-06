Auth actions
============

The plugin bundles a set of actions that cover the typical user-account flow — login, registration, password reset, account validation, and social login. They build on top of `cakedc/users` (which provides the underlying `Users` table, validators, and email logic) and live under `CakeDC\Api\Service\Action\Auth\`.

For JWT-specific flows (token issuance and refresh) see [jwt.md](jwt.md).

| Action | Class | Verb | Required input |
| ------ | ----- | :--: | -------------- |
| Login | `LoginAction` | `POST` | `username`, `password` (configurable field names) |
| Register | `RegisterAction` | `POST` | Whatever your Users register validator requires (typically `username`, `email`, `password`, `password_confirm`, optional `tos`) |
| Social login | `SocialLoginAction` | `POST` | `data` (provider payload), `options` |
| Request password reset | `ResetPasswordRequestAction` | `POST` | `reference` (username or email) |
| Reset password | `ResetPasswordAction` | `POST` | `token`, plus new password fields per `changePassV` validator |
| Request account validation | `ValidateAccountRequestAction` | `POST` | `reference` (username or email) |
| Validate account | `ValidateAccountAction` | `POST` | `token` |

All actions call `$this->Auth->allow($this->getName())` in `initialize()` so they are reachable without an existing session. They still need a permissions rule with `bypassAuth => true` in `config/api_permissions.php`.

Wiring them up
--------------

There's no shipped `AuthService` — you register the actions on your own service in your app:

```php
namespace App\Service;

use CakeDC\Api\Service\Service as ApiService;
use CakeDC\Api\Service\Action\Auth\LoginAction;
use CakeDC\Api\Service\Action\Auth\RegisterAction;
use CakeDC\Api\Service\Action\Auth\ResetPasswordRequestAction;
use CakeDC\Api\Service\Action\Auth\ResetPasswordAction;
use CakeDC\Api\Service\Action\Auth\ValidateAccountRequestAction;
use CakeDC\Api\Service\Action\Auth\ValidateAccountAction;
use CakeDC\Api\Service\Action\Auth\SocialLoginAction;

class AuthService extends ApiService
{
    public function initialize(): void
    {
        parent::initialize();
        $methods = ['method' => ['POST'], 'mapCors' => true];

        $this->mapAction('login',                    LoginAction::class,                  $methods);
        $this->mapAction('register',                 RegisterAction::class,               $methods);
        $this->mapAction('social_login',             SocialLoginAction::class,            $methods);
        $this->mapAction('reset_password_request',   ResetPasswordRequestAction::class,   $methods);
        $this->mapAction('reset_password',           ResetPasswordAction::class,          $methods);
        $this->mapAction('validate_account_request', ValidateAccountRequestAction::class, $methods);
        $this->mapAction('validate_account',         ValidateAccountAction::class,        $methods);
    }
}
```

This exposes `POST /api/auth/{action}` for each.

### Permission rule

Make sure the entire `auth` service can be reached without authentication:

```php
// config/api_permissions.php
return [
    'CakeDC/Auth.api_permissions' => [
        ['role' => '*', 'service' => 'auth', 'action' => '*', 'bypassAuth' => true],
        // ... your other rules ...
    ],
];
```

Login
-----

`LoginAction` validates the input, runs the `cakephp/authentication` identifier through `$this->Auth->getIdentity()`, then returns the user record.

The username field name is configurable per action (handy for email-as-login or multi-tenant apps):

```php
$this->mapAction('login', LoginAction::class, [
    'method'  => ['POST'],
    'mapCors' => true,
    'identifiedField' => 'email',    // default 'username'
    'passwordField'   => 'password', // default 'password'
]);
```

### Request

```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"username":"alex","password":"sekret"}' \
  https://myapi.com/api/auth/login
```

### Response (success)

```json
{
    "status": "success",
    "data": {
        "id": 42,
        "username": "alex",
        "email": "alex@example.com"
    }
}
```

`UserFormattingExtension` strips `created`, `modified`, and `is_superuser` from the payload while preserving `api_token`. Hook into `Action.Auth.onLoginFormat` to add your own fields.

### Failures

* Missing `username` / `password` → `422 Validation failed`.
* Bad credentials → `401 User not found`.

Register
--------

`RegisterAction` defers validation to the Users plugin's `getRegisterValidators()` (which honors `Users.Tos.required` and `Users.Email.validate`).

### Request

```bash
curl -X POST -H 'Content-Type: application/json' --data '{
    "username":"alex",
    "email":"alex@example.com",
    "password":"sekret-12",
    "password_confirm":"sekret-12",
    "tos":1
}' https://myapi.com/api/auth/register
```

### Response

When `Users.Email.validate` is off, the new user is active immediately:

```json
{
    "status": "success",
    "data": {
        "id": 42,
        "username": "alex",
        "email": "alex@example.com",
        "message": "You have registered successfully, please log in"
    }
}
```

With email validation on, the message changes to *"Please validate your account before log in"* and the user must complete the `validate_account` flow before they can log in.

`RegisterAction` dispatches `CakeDC\Users\Plugin::EVENT_BEFORE_REGISTER` so app code can preprocess the entity, then `Action.Auth.onRegisterFormat` for response shaping.

### Validation failures

```json
{
    "status": "error",
    "message": "Validation failed",
    "code": 422,
    "data": {
        "email": {"_required": "This field is required"},
        "password": {"_required": "This field is required"}
    }
}
```

Request password reset
----------------------

Generates a reset token, stores it on the user, and emails it (using `cakedc/users`' configured mailer).

```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"reference":"alex@example.com"}' \
  https://myapi.com/api/auth/reset_password_request
```

Response (success or generic failure — the action does **not** reveal whether the user exists):

```json
{
    "status": "success",
    "data": {
        "message": "Please check your email to continue with password reset process",
        "token": "..."
    }
}
```

If the reference doesn't match a user, the response is `404 User <reference> was not found`.

Reset password
--------------

The user clicks the link in the email, lands on your app, and submits the new password with the token:

```bash
curl -X POST -H 'Content-Type: application/json' --data '{
    "token":"3f9c…",
    "password":"new-pass-12",
    "password_confirm":"new-pass-12"
}' https://myapi.com/api/auth/reset_password
```

The action validates the token (`Users::validate($token)`), then applies the new password using the `changePassV` validator on the Users table.

Request account validation email
--------------------------------

When `Users.Email.validate` is enabled, newly-registered users start out inactive. To re-send the validation email:

```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"reference":"alex@example.com"}' \
  https://myapi.com/api/auth/validate_account_request
```

Errors:

* Unknown reference → `404 User <reference> was not found`.
* User already active → `404 User <reference> is already active`.

Validate account
----------------

User submits the token from the validation email:

```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"token":"3f9c…"}' \
  https://myapi.com/api/auth/validate_account
```

Activates the account by calling `Users::validate($token, 'activateUser')`.

Social login
------------

`SocialLoginAction` delegates to `cakedc/users`' `socialLogin($data, $options)` to complete an OAuth round-trip. Use it once your frontend has obtained the provider payload (Google ID token, Facebook access token, etc.).

```bash
curl -X POST -H 'Content-Type: application/json' --data '{
    "data":    { "provider": "google", "id_token": "…" },
    "options": { "validate_email": true }
}' https://myapi.com/api/auth/social_login
```

A successful call returns the matched (or freshly created) user record. Failures surface as `503 Invalid token or user account already validated`.

For JWT social login (returning access + refresh tokens instead of just the user), use `JwtSocialLoginAction` — see [jwt.md](jwt.md).

Customizing payloads
--------------------

Two extension points are enough for most apps:

* **`Action.Auth.onLoginFormat`** — fired after a successful login. Set `$event->setResult($user)` to replace the payload.
* **`Action.Auth.onRegisterFormat`** — fired after a successful registration. Same mechanic.

`UserFormattingExtension` listens to both and removes audit fields by default. Disable it (or replace it) if you need to expose those fields.

For deeper changes, subclass the action and override `execute()` or the `_afterIdentifyUser()` / `_afterRegister()` hooks, then point `mapAction()` at your subclass.
