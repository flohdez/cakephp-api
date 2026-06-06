Collections (bulk endpoints)
============================

Collection actions process many entities in a single request, so a client can add, edit, or delete a batch of records via one HTTP call. The plugin ships three reusable actions and an opt-in `CollectionExtension` that wires them up at `/{resource}/bulk`.

Bundled classes
---------------

| Class | Behavior |
| ----- | -------- |
| `CakeDC\Api\Service\Action\Collection\AddEditAction` | POST (add) or PUT (edit) a numerically-indexed array of entity payloads. |
| `CakeDC\Api\Service\Action\Collection\DeleteAction` | DELETE a numerically-indexed array of entities (only their `id` is required). |
| `CakeDC\Api\Service\Action\Collection\CollectionAction` | Base used by the two above; not registered directly. |

Enabling bulk routes
--------------------

### Option A — `CollectionExtension`

Attach `CakeDC\Api\Service\Extension\CollectionExtension` to your Service. On `Service.beforeDispatch`, it auto-registers the three routes (POST/PUT/DELETE on `/bulk`) with CORS support.

```php
namespace App\Service;

use CakeDC\Api\Service\CrudService;
use CakeDC\Api\Service\Extension\CollectionExtension;

class PostsService extends CrudService
{
    public array $extensions = [CollectionExtension::class];
}
```

### Option B — manual `mapAction()`

Useful if you want to swap in custom action classes or change the path:

```php
use CakeDC\Api\Service\Action\Collection\AddEditAction;
use CakeDC\Api\Service\Action\Collection\DeleteAction;

public function initialize(): void
{
    parent::initialize();

    $this->mapAction('bulkAdd', AddEditAction::class, [
        'method' => ['POST'],   'mapCors' => true, 'path' => 'bulk',
    ]);
    $this->mapAction('bulkEdit', AddEditAction::class, [
        'method' => ['PUT'],    'mapCors' => true, 'path' => 'bulk',
    ]);
    $this->mapAction('bulkDelete', DeleteAction::class, [
        'method' => ['DELETE'], 'mapCors' => true, 'path' => 'bulk',
    ]);
}
```

Payload shape
-------------

Bulk endpoints expect a **numerically-indexed array** of entity payloads — each top-level numeric key carries one entity's fields.

### Bulk add + edit (mixed)

When a payload entry includes an `id`, it is treated as an edit; otherwise it's an add.

```bash
curl --request POST \
  --url https://myapi.com/api/posts/bulk \
  --header 'content-type: multipart/form-data; boundary=---xxx' \
  --form '0[id]=15'                                            \
  --form '0[title]=edit existing post title for id 15'         \
  --form '1[title]=this is a new post'
```

JSON works too:

```bash
curl -X POST -H 'content-type: application/json' \
  --data '[{"id":15,"title":"edit existing post"},{"title":"new post"}]' \
  "https://myapi.com/api/posts/bulk"
```

### Bulk delete

Each entry must include the primary key.

```bash
curl --request DELETE \
  --url https://myapi.com/api/posts/bulk \
  --header 'content-type: application/json' \
  --data '[{"id":14},{"id":15}]'
```

Response shape
--------------

Per-entity results are returned in a parallel array. Successful entries carry the saved entity; failed entries carry the validation errors at the same index.

```json
{
  "status": "success",
  "data": [
    {"id": 15, "title": "edit existing post title for id 15"},
    {"id": 26, "title": "this is a new post"}
  ]
}
```

If any entry fails validation, the response is JSend `error` and `data` contains entity-shaped error objects for the failing indexes.

Notes
-----

* All entries run in a single transaction by default; a failure rolls the batch back.
* The bulk routes inherit the parent service's auth / extension config, so RBAC permissions on `bulkAdd` / `bulkEdit` / `bulkDelete` should be set explicitly in `config/api_permissions.php` if you've locked down the regular CRUD actions.
* For more advanced merge / dedupe behavior, subclass `AddEditAction` and reference your subclass from `mapAction()` instead of the bundled one.
