CRUD
====

`CrudService` and the bundled `Crud*Action` classes implement a full REST CRUD lifecycle over any ORM `Table`. The auto-discoverable `FallbackService` provides the same behavior for any table that doesn't have an explicit Service class.

Demo schema
-----------

```sql
CREATE TABLE `blogs` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `name` VARCHAR(255) NOT NULL,
  `description` TEXT NOT NULL,
  `created` DATETIME NOT NULL,
  `modified` DATETIME NOT NULL,
  PRIMARY KEY (`id`)
);

CREATE TABLE `posts` (
  `id` INT(11) NOT NULL AUTO_INCREMENT,
  `blog_id` INT(11) NOT NULL,
  `name` VARCHAR(255) NOT NULL,
  `body` TEXT NOT NULL,
  `created` DATETIME NOT NULL,
  `modified` DATETIME NOT NULL,
  PRIMARY KEY (`id`)
);
```

With these tables, the plugin exposes — without writing any service class — `/api/blogs`, `/api/blogs/{id}`, `/api/blogs/{id}/posts`, and `/api/posts/{id}` through `FallbackService`.

Endpoints
---------

| Verb | Path | Action | Notes |
| ---- | ---- | ------ | ----- |
| `GET` | `/api/{table}` | `CrudIndexAction` | Paginated list. |
| `GET` | `/api/{table}/{id}` | `CrudViewAction` | Single entity. |
| `POST` | `/api/{table}` | `CrudAddAction` | Create. |
| `PUT` | `/api/{table}/{id}` | `CrudEditAction` | Replace / partial-patch. |
| `DELETE` | `/api/{table}/{id}` | `CrudDeleteAction` | Delete. |
| `OPTIONS` | `/api/{table}` | `CrudDescribeAction` | Schema, validators, associations, HATEOAS links. |

Two-level nesting via the parent table's `HasMany` associations:

| Verb | Path |
| ---- | ---- |
| `GET` | `/api/blogs/{id}/posts` |
| `GET` | `/api/blogs/{id}/posts/{post_id}` |
| `POST` | `/api/blogs/{id}/posts` |
| `PUT` | `/api/blogs/{id}/posts/{post_id}` |
| `DELETE` | `/api/blogs/{id}/posts/{post_id}` |

The nested `Nested` extension automatically applies the parent FK to queries and patches.

Examples
--------

All responses use the default `JSend` renderer.

### Index

```bash
curl -i "https://myapi.com/api/blogs?limit=2"
```

```json
{
  "status": "success",
  "data": [
    {"id": 1, "name": "alex",  "description": "", "created": null},
    {"id": 2, "name": "frenk", "description": "", "created": null}
  ],
  "pagination": {"page": 1, "limit": 2, "pages": 12, "count": 23}
}
```

#### Sorting

```bash
curl -i "https://myapi.com/api/blogs?sort=name&direction=desc"
```

#### Filtering

```bash
curl -i "https://myapi.com/api/blogs?name\$like=alex&created\$ge=2020-01-01"
```

#### Including relations

```bash
curl -i "https://myapi.com/api/blogs?include_relations=Posts,Tags"
curl -i "https://myapi.com/api/blogs?include_direct=1"   # auto-include BelongsTo + HasOne
```

#### Autocomplete payload

```bash
curl -i "https://myapi.com/api/blogs?autocomplete_list=1"
```

### View

```bash
curl -i "https://myapi.com/api/blogs/1"
```

```json
{
  "status": "success",
  "data": {"id": 1, "name": "alex", "description": "alex blog", "created": null}
}
```

Not found:

```json
{"status": "error", "message": "Record not found in table \"blogs\"", "code": 404, "data": null}
```

### Add

```bash
curl --data 'name=Jorge&description=Jorge blog' "https://myapi.com/api/blogs"
```

```json
{
  "status": "success",
  "data": {"id": 25, "name": "Jorge", "description": "Jorge blog", "created": "2024-06-06T10:08:39+00:00"}
}
```

Validation failure (`422`):

```json
{
  "status": "error",
  "message": "Validation failed",
  "code": 422,
  "data": {"name": {"_required": "This field is required"}}
}
```

### Edit

`PUT` is required — `POST` on `/blogs/{id}` returns 405/404.

```bash
curl -X PUT --data 'description=Jorge best blog' "https://myapi.com/api/blogs/25"
```

```json
{"status": "success", "data": {"id": 25, "name": "Jorge", "description": "Jorge best blog"}}
```

### Delete

```bash
curl -X DELETE "https://myapi.com/api/blogs/25"
```

```json
{"status": "success", "data": true}
```

### Describe (OPTIONS)

```bash
curl -X OPTIONS "https://myapi.com/api/blogs"
```

Returns Table schema, validation rules, and associations. Useful for client-side form generation.

### Nested resources

```bash
curl -i "https://myapi.com/api/blogs/1/posts"
```

```json
{
  "status": "success",
  "data": [
    {"id": 1, "blog_id": 1, "name": "test", "body": ""},
    {"id": 2, "blog_id": 1, "name": "aaa",  "body": ""}
  ],
  "pagination": {"page": 1, "limit": 20, "pages": 1, "count": 2}
}
```

CRUD events
-----------

For hooking into the CRUD pipeline (e.g. adding `where` conditions, transforming entities), listen to:

| Event | Where | Use case |
| ----- | ----- | -------- |
| `Action.Crud.onFindEntities` | Building the Index query | Add custom conditions, joins. |
| `Action.Crud.afterFindEntities` | After the Index query runs | Decorate the resultset; emit metadata. |
| `Action.Crud.onFindEntity` | Building the View/Edit/Delete query | Add contain / conditions. |
| `Action.Crud.onPatchEntity` | After `Table::patchEntity` in Add/Edit | Set computed fields, validate cross-field. |

A custom CRUD service can implement `implementedEvents()` and listen to these directly, or you can write a custom Extension. See [extensions.md](extensions.md).

Replacing or disabling default verbs
------------------------------------

Override `$_actionsClassMap` in your Service:

```php
class BlogsService extends CrudService
{
    protected array $_actionsClassMap = [
        // Use a custom Index action with extra business logic
        'index'  => \App\Service\Action\Blogs\IndexAction::class,
        // Keep stock view/add/edit
        'view'   => \CakeDC\Api\Service\Action\CrudViewAction::class,
        'add'    => \CakeDC\Api\Service\Action\CrudAddAction::class,
        'edit'   => \CakeDC\Api\Service\Action\CrudEditAction::class,
        // 'delete' omitted ⇒ DELETE returns 404
    ];
}
```

Bulk operations
---------------

For batch add / edit / delete on the same endpoint, see [collections.md](collections.md).
