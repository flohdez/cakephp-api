Roadmap and feature status
==========================

Current features (10.x)
-----------------------

### Service & action architecture
* API surface modeled as **Services** containing **Actions**, with a documented event lifecycle (`Action.beforeProcess` → `onAuth` → `beforeValidate` → `beforeExecute` → `afterProcess`).
* Built-in service bases: `CrudService`, `NestedCrudService`, `FallbackService` (auto-CRUD for any Table), `ListingService`, `DescribeService`.
* Routing via `ApiRouter` under `/api/{service}/...`, with optional URL versioning (`/api/v1/...`).
* Dependency injection through CakePHP's container via `ContainerInjectorMiddleware`.

### CRUD
* Full CRUD over any ORM Table with automatic association handling.
* Two-level nested resources (parent → child) via `NestedCrudService` / `FallbackService`.
* Bulk endpoints (`bulkAdd` / `bulkEdit` / `bulkDelete`) via the `CollectionExtension`.
* OPTIONS-based self-description per resource via `CrudDescribeAction`.

### Index extensions
* `Paginate` — offset/limit pagination with `page`/`limit`/`pages`/`count` metadata.
* `CursorPaginate` — Twitter-style cursor pagination (`since_id` / `max_id`).
* `Sort` — single-field sort via `sort`/`direction`.
* `ExtendedSort` — multi-field JSON-encoded sort.
* `Filter` — per-field WHERE conditions with comparison/LIKE suffixes (`$ge`, `$le`, `$like`, etc.).
* `CrudRelations` — eager-load related entities via `include_relations` / `include_direct`.
* `CrudHateoas` — HATEOAS `links` metadata for index/view/add/edit.
* `CrudAutocompleteList` — minimal id/display payload for typeahead UIs.
* `Nested` — parent-key filtering for nested resources.

### Other extensions
* `Cors` — configurable CORS headers for cross-origin clients.
* `Log` (service-level) — request/response logging with timing.
* `OptionsHandler` (service-level) — short-circuits HTTP OPTIONS with CORS headers.

### Renderers
* `JSend` (default), `Json`, `Xml`, `Raw`, `File`, `Flysystem`.

### Auth
* Authentication delegated to `cakephp/authentication`: Session, Form, Token, JWT (HS512) — wired in `ApiInitializer::getAuthenticationService()`.
* Authorization delegated to `cakephp/authorization` with `ApiRbac` (config-driven role/service/action/method rules).
* JWT login / refresh / social-login actions ship with the plugin.

Status notes
------------

* The pre-10.x in-plugin Auth component (Token authenticator, Simple Rbac authorize) has been **removed**. Auth now flows through the standard CakePHP authentication/authorization middlewares.
* The PSR-7 middleware migration is complete; legacy `RequestHandlerMiddleware` is retained only as a thin compatibility shim and should not be used in new code.

Desired / future features
-------------------------

* Deeper nesting beyond two levels.
* Rate limiting / throttling extension.
* File storage API on top of the existing `FlysystemRenderer`.
* GraphQL adapter on top of the Service/Action layer.
