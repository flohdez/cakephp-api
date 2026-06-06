Actions
=======

An **Action** is a single operation handled by a Service. It's the smallest unit of business logic in the plugin and has a well-defined lifecycle that extensions can hook into.

Bundled actions
---------------

| Action | Verb | Purpose |
| ------ | ---- | ------- |
| `CrudIndexAction` | `GET /` | List entities. Hooks into `Action.Crud.onFindEntities` / `afterFindEntities`. |
| `CrudViewAction` | `GET /{id}` | Read one entity. Hooks into `Action.Crud.onFindEntity`. |
| `CrudAddAction` | `POST /` | Create. Hooks into `Action.Crud.onPatchEntity`. |
| `CrudEditAction` | `PUT /{id}` (and `PATCH`) | Update. Hooks into `Action.Crud.onPatchEntity`. |
| `CrudDeleteAction` | `DELETE /{id}` | Delete. |
| `CrudDescribeAction` | `OPTIONS /` (and `/{id}`) | Return Table schema, validators, associations, HATEOAS links. |
| `ListAction` | `GET /` (under `ListingService`) | Enumerate available services. |
| `DescribeAction` | `GET /` (under `DescribeService`) | Standalone describe endpoint that delegates to a CRUD service's `CrudDescribeAction`. |
| `DummyAction` | — | No-op used for CORS preflight responses (`*_cors` routes). |
| Auth actions | `POST` | See [Auth/actions.md](Auth/actions.md) and [Auth/jwt.md](Auth/jwt.md). |

Creating a custom Action
------------------------

```php
namespace App\Service\Action\Blogs;

use CakeDC\Api\Service\Action\Action;
use CakeDC\Api\Exception\ValidationException;

class StatsAction extends Action
{
    public function validates(): bool
    {
        if (!$this->getData('range')) {
            throw new ValidationException('range parameter is required');
        }

        return true;
    }

    public function execute(): mixed
    {
        return [
            'posts'    => 42,
            'comments' => 130,
        ];
    }
}
```

Then register it on the service:

```php
public function initialize(): void
{
    parent::initialize();
    $this->mapAction('stats', StatsAction::class, [
        'method'  => ['GET'],
        'mapCors' => true,
    ]);
}
```

Lifecycle and events
--------------------

`Action::process()` dispatches the following events in order. Listeners receive the action as the event subject; some events accept a stop signal.

1. **`Action.beforeProcess`** — pre-processing hook. Stoppable.
2. **`Action.onAuth`** — action-level auth check. Stoppable. The `AuthenticationExtension` enforces identity here.
3. **`Action.beforeValidate`** — pre-validation hook. Stoppable. If stopped, `Action.beforeValidateStopped` fires.
4. `validates()` is called — see below.
5. **`Action.validationFailed`** — only when `validates()` returns `false`.
6. **`Action.beforeExecute`** — pre-execution hook. Stoppable. If stopped, `Action.beforeExecuteStopped` fires.
7. The action body runs — `execute()` or `action(...)` (see below).
8. **`Action.afterProcess`** — receives `['result' => $result]`. Extensions like `CrudHateoas` add links here.

### `execute()` vs `action(...)`

Two conventions are supported for the action body:

* **`execute()`** — no arguments. Read inputs via `$this->getData('field')`, the route via `$this->getRoute()`, etc. Most actions use this style.
* **`action(...)`** — typed method whose parameter names match request fields. The plugin reflects the signature and binds parameters by name from parsed input. Useful for self-documenting auto-typed inputs.

If both exist, `action()` takes precedence.

### `validates()`

Return `true` to proceed, `false` to abort (fires `Action.validationFailed` and the dispatcher throws `ValidationException`), or `throw new ValidationException(...)` directly to attach detailed entity errors.

```php
public function validates(): bool
{
    $errors = $this->_table->newEntity($this->getData())->getErrors();
    if ($errors) {
        throw new ValidationException('Invalid input', 422, null, $errors);
    }
    return true;
}
```

CRUD actions specifically
-------------------------

A complete catalog of all events the plugin dispatches — including payloads and stoppability — is in [events.md](events.md).

CRUD actions extend `CrudAction`, which provides the ORM plumbing and extra events:

| Event | Where | Used by |
| ----- | ----- | ------- |
| `Action.Crud.onFindEntities` | `_getEntities()` (Index) | `Sort`, `ExtendedSort`, `Paginate`, `CursorPaginate`, `Filter`, `CrudRelations`, `CrudAutocompleteList`, `Nested`. |
| `Action.Crud.afterFindEntities` | After running the index query | `Paginate`, `CursorPaginate` (append metadata). |
| `Action.Crud.onFindEntity` | `_getEntity()` (View / Edit / Delete) | `CrudRelations`, `Nested`. |
| `Action.Crud.onPatchEntity` | `_patchEntity()` (Add / Edit) | `Nested` (sets parent FK on the entity). |

Customization hooks on `CrudAction`:

| Method | Purpose |
| ------ | ------- |
| `_newEntity()` | Create a fresh entity. Override to set defaults. |
| `_patchEntity($entity, $data, $options)` | Apply data to an entity. |
| `_getEntities()` | Build/execute the index query. |
| `_getEntity($pk)` | Build/execute the single-entity query. |
| `_save($entity)` | Save, throwing `ValidationException` on failure. |
| `_describe()` | Build the schema metadata returned by `CrudDescribeAction`. |

Accessing inputs
----------------

| What | How |
| ---- | --- |
| Route parameters (e.g. `:id`) | `$this->_id`, `$this->_parentId`, or `Hash::get($this->getRoute(), 'param')`. |
| Parsed request data (body or query depending on verb) | `$this->getData()` (all), `$this->getData('field')` (one), `$this->getData('a.b')` (nested). |
| Current request | `$this->getService()->getRequest()`. |
| Authenticated identity | `$this->getIdentity()` (returns the `CakeDC/Auth` identity, or `null` if anonymous). |

Returning data
--------------

The return value of `execute()` / `action()` is wrapped in a `Result` and passed to the configured Renderer. Return:

* an array — rendered as JSend `data` (or the renderer's equivalent),
* an entity / resultset — serialized by the ORM,
* a `Result` instance — for fine-grained control (status code, headers, payload).

To set HTTP status manually:

```php
public function execute()
{
    $result = $this->getResult();
    $result->setCode(202);
    return $payload;
}
```
