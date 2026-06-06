Extensions
==========

Extensions are event listeners that decorate actions (or services) with cross-cutting behavior — pagination, sorting, CORS, HATEOAS, relations, logging, etc. They are referenced by alias from the `Extension` arrays in the `Api.Service` config cascade and resolved through the CakePHP plugin namespace (e.g. `'CakeDC/Api.Cors'` → `CakeDC\Api\Service\Action\Extension\CorsExtension`).

Action-level extensions
-----------------------

Configure under `Api.Service.<scope>.Action.<scope>.Extension`:

```php
'Action' => [
    'default' => [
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
```

### Available action extensions

| Alias | Scope | Listens to | Purpose |
| ----- | ----- | ---------- | ------- |
| `CakeDC/Api.Cors` | All actions | `Action.beforeProcess` | Adds CORS headers. Config: `origin` (default `['*']`), `methods`, `headers` (default includes `X-CSRF-Token`, `Content-Type`, `Authorization`), `maxAge` (default 300). |
| `CakeDC/Api.Sort` | Index | `Action.Crud.onFindEntities` | Single-field sort. Reads `sort` and `direction` query params. Override field names via `sortField` / `directionField` config. |
| `CakeDC/Api.ExtendedSort` | Index | `Action.Crud.onFindEntities` | Multi-field sort encoded as JSON in `sort` param, e.g. `?sort={"name":"asc","created":"desc"}`. |
| `CakeDC/Api.Paginate` | Index | `Action.Crud.onFindEntities`, `Action.Crud.afterFindEntities` | Page/limit pagination. Reads `page` and `limit`. Emits `pagination: { page, limit, pages, count }` metadata. Config: `defaultLimit` (20). |
| `CakeDC/Api.CursorPaginate` | Index | `Action.Crud.onFindEntities`, `Action.Crud.afterFindEntities` | Cursor pagination (Twitter-style). Reads `since_id` (forward) / `max_id` (backward) plus `count`. Emits prev/next links in metadata. |
| `CakeDC/Api.Filter` | Index | `Action.Crud.onFindEntities` | Per-field `WHERE` from query params with operator suffixes: `field` (equality / `IN`), `field$ge`, `field$le`, `field$gt`, `field$lt`, `field$ne`, `field$like`, `field$llike` (left `%term`), `field$rlike` (right `term%`). |
| `CakeDC/Api.CrudHateoas` | All CRUD | `Action.afterProcess` | Appends a `links` collection (self, add, edit, delete, index, plus relations and parent links for nested services). |
| `CakeDC/Api.CrudRelations` | Index, View | `Action.Crud.onFindEntities`, `Action.Crud.onFindEntity` | Eager-loads related entities. Reads `include_relations=Authors,Comments` (or legacy `include_associations`). With `include_direct=1`, auto-includes all `BelongsTo` and `HasOne`. |
| `CakeDC/Api.CrudAutocompleteList` | Index | `Action.Crud.onFindEntities` | When `autocomplete_list=1` is set, restricts the SELECT to the primary key plus the display field — useful for typeahead dropdowns. |
| `CakeDC/Api.Nested` | All CRUD (auto-attached by `NestedCrudService`) | `Action.Crud.onFindEntities`, `Action.Crud.onFindEntity`, `Action.Crud.onPatchEntity` | Filters queries by parent FK on index/view and sets parent FK on patched entities for add/edit. Driven by the route's `parentId`. |

Auth-related action extensions:

| Alias | Purpose |
| ----- | ------- |
| `CakeDC/Api.Authentication` | Enforces identity for protected actions. Throws `UnauthenticatedException` when identity missing and the action isn't in `unauthenticatedActions`. Config: `requireIdentity` (default `true`), `identityAttribute`, `logoutRedirect`. |
| `CakeDC/Api.UserFormatting` | Hooks `Action.Auth.onLoginFormat` and `Action.Auth.onRegisterFormat`. Strips `created`, `modified`, `is_superuser` from user payloads while preserving `api_token`. |

Service-level extensions
------------------------

These attach to the **Service** (not an Action) and listen for service events. They are configured on the service class itself (typically as `$extensions = [...]`) rather than via `Api.Service.*.Action.*.Extension`.

| Class | Listens to | Purpose |
| ----- | ---------- | ------- |
| `CakeDC\Api\Service\Extension\CollectionExtension` | `Service.beforeDispatch` | Registers `bulkAdd` / `bulkEdit` / `bulkDelete` routes (POST / PUT / DELETE on `/bulk`) for batch operations. See [collections.md](collections.md). |
| `CakeDC\Api\Service\Extension\LogExtension` | `Service.beforeDispatch`, `Service.afterDispatch` | Logs URL, method, request payload, duration (ms), and result to the `api` log scope. Configurable via the `Api.Log` config block. |
| `CakeDC\Api\Service\Extension\OptionsHandlerExtension` | `Service.beforeDispatch` | Short-circuits OPTIONS preflight requests, returning 200 with CORS headers. |

Writing a custom extension
--------------------------

An extension extends `CakeDC\Api\Service\Action\Extension\Extension` (action-level) or `CakeDC\Api\Service\Extension\Extension` (service-level) and implements `implementedEvents()`:

```php
namespace App\Service\Action\Extension;

use Cake\Event\EventInterface;
use CakeDC\Api\Service\Action\Extension\Extension;

class CapitalizeNameExtension extends Extension
{
    public function implementedEvents(): array
    {
        return [
            'Action.Crud.afterFindEntities' => 'capitalize',
        ];
    }

    public function capitalize(EventInterface $event, $entities)
    {
        foreach ($entities as $entity) {
            $entity->name = strtoupper($entity->name);
        }
    }
}
```

Reference it from config:

```php
'Extension' => [
    'CakeDC/Api.Cors',
    'App.CapitalizeName', // resolved as App\Service\Action\Extension\CapitalizeNameExtension
],
```

### Disabling an extension per action

Set the extension entry to `false` at a more specific cascade level:

```php
'Service' => [
    'reports' => [
        'Action' => [
            'Index' => [
                'Extension' => [
                    'CakeDC/Api.Paginate' => false, // disable pagination for /api/reports
                ],
            ],
        ],
    ],
],
```
