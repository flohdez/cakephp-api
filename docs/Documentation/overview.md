Overview
========

The CakeDC API plugin exposes a versioned REST API in your CakePHP app using a **Service → Action** architecture. Each URL maps to a `Service` that hosts one or more `Action`s; the dispatch is orchestrated by a PSR-7 middleware chain mounted under `/api`.

Request lifecycle
-----------------

```
HTTP request
   │
   ▼
ContainerInjectorMiddleware   ── attaches DI container to the request
BodyParserMiddleware          ── decodes JSON / form / xml bodies
ParseApiRequestMiddleware     ── matches URL, picks Service class, prepares Action
AuthenticationMiddleware      ── runs identifiers / authenticators (Session, Form, Token, JWT)
AuthorizationMiddleware       ── installs the Authorization service for the request
RequestAuthorizationMiddleware── enforces ApiRbac on the matched Service/Action
ProcessApiRequestMiddleware   ── dispatches the Action and renders the Result
   │
   ▼
HTTP response
```

The middleware chain is declared as configuration (`Api.Middleware` in `config/api.php`) and built by `CakeDC\Api\Plugin::routes()`. Reordering or replacing any link is purely a config change — no code edits required.

Core concepts
-------------

### Service

A **Service** groups operations on a resource. Concrete bases:

| Class | Purpose |
| ----- | ------- |
| `Service` (abstract) | Generic base. Use when no Table is involved. |
| `CrudService` (abstract) | Wires CRUD actions to an ORM Table. Override `$_table`, `$_idName`. |
| `NestedCrudService` (abstract) | Adds parent-key handling for one level of nesting. |
| `FallbackService` (concrete) | Default service used when no explicit class exists. Mirrors any table, including its `HasMany` children up to one level deep. Set via `Api.ServiceFallback`. |
| `ListingService` (concrete) | Implements `/api/list` — returns all auto-discovered table services. |
| `DescribeService` (concrete) | Implements `/api/describe/{service}` — returns schema, validators, associations. |

A Service is discovered via the URL `/{prefix}/{service}/{action}`. `ServiceLocator` resolves the service name against:

1. App's `App\Service\…` namespace (versioned: `App\Service\v1\…` when `useVersioning => true`).
2. Each plugin listed in `Api.serviceLookupPlugins` plus `CakeDC/Api` itself.
3. Falls back to `Api.ServiceFallback` if no class is found.

### Action

An **Action** is a single operation on a Service. Built-in action types:

| Family | Classes |
| ------ | ------- |
| CRUD | `CrudIndexAction`, `CrudViewAction`, `CrudAddAction`, `CrudEditAction`, `CrudDeleteAction`, `CrudDescribeAction` |
| Collection (bulk) | `Collection\AddEditAction`, `Collection\DeleteAction`, `Collection\CollectionAction` |
| Introspection | `DescribeAction`, `ListAction`, `DummyAction` |
| Auth | `LoginAction`, `RegisterAction`, `JwtLoginAction`, `JwtRefreshAction`, `JwtSocialLoginAction`, `SocialLoginAction`, `ResetPasswordAction`, `ResetPasswordRequestAction`, `ValidateAccountAction`, `ValidateAccountRequestAction` |

A Service resolves which Action to run by either:

1. **`$_actionsClassMap`** — explicit map of action name → FQCN. `CrudService` uses this to map `index`, `view`, `add`, `edit`, `delete`, `describe` to the bundled `Crud*Action` classes. Override an entry to swap in your own action; remove one to disable a verb.
2. **Convention** — `{ServiceName}{ActionName}Action` under the service's `Action` sub-namespace. For `App\Service\FooService` and action name `publish`, that's `App\Service\Action\FooPublishAction`.

Custom routes are registered with `mapAction()` from inside the Service's `initialize()`. See [services.md](services.md) and [actions.md](actions.md).

### Action lifecycle and events

Each Action runs `process()`, which dispatches a documented sequence of events. Listeners (such as extensions) can hook in or stop the flow.

| Order | Event | Stoppable | Notes |
| ----- | ----- | --------- | ----- |
| 1 | `Action.beforeProcess` | yes | First hook; passed `['action' => $this]`. |
| 2 | `Action.onAuth` | yes | Action-level auth check. Extensions like `AuthenticationExtension` listen here. |
| 3 | `Action.beforeValidate` | yes | If stopped, fires `Action.beforeValidateStopped` and returns the listener's result. |
| 4 | (calls `validates()`) | — | Default returns `true`. Throw `ValidationException` on failure or return `false`. |
| 5 | `Action.validationFailed` | — | Only when `validates()` returns false. |
| 6 | `Action.beforeExecute` | yes | If stopped, fires `Action.beforeExecuteStopped`. |
| 7 | (calls `execute()` or `action(...)`) | — | `action(...)` is invoked via reflection with route/request params bound by name; otherwise `execute()` runs. |
| 8 | `Action.afterProcess` | — | Receives `['result' => $result]`. |

`CrudAction` adds events around the ORM calls:

| Event | Where | Payload |
| ----- | ----- | ------- |
| `Action.Crud.onFindEntities` | `_getEntities()` in Index | mutable Query — extensions modify it (Sort, Filter, Paginate, CrudRelations, Nested). |
| `Action.Crud.afterFindEntities` | After `Index` runs the query | resultset + pagination metadata. |
| `Action.Crud.onFindEntity` | `_getEntity()` in View/Edit/Delete | single-entity Query. |
| `Action.Crud.onPatchEntity` | `_patchEntity()` in Add/Edit | entity + data being applied. |

Service-level events (dispatched from `Service`):

| Event | Where | Purpose |
| ----- | ----- | ------- |
| `Service.beforeDispatch` | Before action resolution | Used by `CollectionExtension`, `LogExtension`, `OptionsHandlerExtension`. |
| `Service.beforeProcess` | Before delegating to Action | Hook for cross-action setup. |
| `Service.afterDispatch` | After response prepared | `LogExtension` measures duration here. |

### Extensions

Extensions decorate Actions (or Services) with cross-cutting behavior — pagination, sorting, CORS, HATEOAS, etc. They are simply event listeners, attached via the `Extension` arrays in the Service/Action config cascade. See [extensions.md](extensions.md).

### Parsers and Renderers

* **Parser** — converts the HTTP request into action input. The default `FormParser` reads body data on POST/PUT and query parameters otherwise. Configured by `Api.parser` or the Service's `parserClass`. See [parsers.md](parsers.md).
* **Renderer** — converts the `Result` into the HTTP response. Built-ins: `JSend` (default), `Json`, `Xml`, `Raw`, `File`, `Flysystem`. Configured by `Api.renderer` or the Service's `rendererClass`. See [renderers.md](renderers.md).

A complete catalog of dispatched events with their payloads is in [events.md](events.md).

### Auth (10.x)

Authentication and authorization are delegated to the `cakephp/authentication` and `cakephp/authorization` plugin middlewares. `CakeDC\Api\ApiInitializer` is the single source of truth for which identifiers, authenticators, and policy resolvers are wired up:

* Identifiers: `JwtSubject`, `Password` (ORM), `Token` (`api_token` field).
* Authenticators: `Session`, `CakeDC/Auth.Form`, `Token` (query param or header), `Jwt` (HS512, header `Authorization: Bearer …`).
* Authorization: `MapResolver` wrapping `CollectionPolicy([RbacPolicy(ApiRbac)])`, plus the `OrmResolver` for entity-policy classes.

RBAC rules live in `config/api_permissions.php` (copied from the shipped `.default`) — see [auth.md](auth.md).

Status codes
------------

The framework normalizes common errors to HTTP codes:

| Code | Meaning |
| ---- | ------- |
| 200 | OK |
| 401 | Unauthenticated — credentials missing or invalid. |
| 403 | Forbidden — authenticated but not authorized for the action. |
| 404 | Service/action/record not found. |
| 405 | HTTP method not allowed for this route. |
| 409 | Required argument missing / conflicting state. |
| 422 | Validation failed (entity errors returned in `data`). |
| 500 | Unhandled error. |
