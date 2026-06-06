JSend renderer
==============

`CakeDC\Api\Service\Renderer\JSendRenderer` is the default response renderer. It implements the [JSend specification](https://github.com/omniti-labs/jsend) — a small set of conventions for the shape of a JSON response from a web service.

Content type: `application/json`. Also accepts `text/json` and `text/javascript`.

Enable
------

It is already the default. To enable it explicitly:

```php
'Api' => [
    'renderer' => 'CakeDC/Api.JSend',
],
```

Envelope
--------

Every response uses the same top-level envelope:

| Field | Type | When present |
| ----- | ---- | ------------ |
| `status` | string | Always. `"success"` for 2xx/3xx, `"error"` for 4xx/5xx. |
| `data` | mixed | Always. The payload (entity, list, or `null` on most errors). Validation errors land here. |
| `message` | string | Errors. Human-readable summary. |
| `code` | int | Errors. The HTTP status code. |
| `pagination` | object | When emitted by `Paginate` / `CursorPaginate`. |
| `links` | array | When emitted by `CrudHateoas`. |
| `trace` | array | Only when `Configure::read('debug')` is `true`. |

### Success — Index

`GET /api/blogs?limit=2`

```json
{
    "status": "success",
    "data": [
        {"id": 1, "name": "alex"},
        {"id": 2, "name": "frenk"}
    ],
    "pagination": {"page": 1, "limit": 2, "pages": 12, "count": 23}
}
```

### Success — View

`GET /api/blogs/1`

```json
{
    "status": "success",
    "data": {"id": 1, "name": "alex", "description": "alex blog"},
    "links": [
        {"name": "index",  "href": "/api/blogs",         "rel": "blogs",  "method": "GET"},
        {"name": "edit",   "href": "/api/blogs/1",       "rel": "blogs",  "method": "PUT"},
        {"name": "delete", "href": "/api/blogs/1",       "rel": "blogs",  "method": "DELETE"}
    ]
}
```

### Error — record not found

`GET /api/blogs/9999`

```json
{
    "status": "error",
    "message": "Record not found in table \"blogs\"",
    "code": 404,
    "data": null
}
```

### Error — validation failed

`POST /api/blogs` with missing required fields:

```json
{
    "status": "error",
    "message": "Validation failed",
    "code": 422,
    "data": {
        "name": {"_required": "This field is required"}
    }
}
```

### Error — debug trace

When `debug` is on, the envelope includes a stack trace:

```json
{
    "status": "error",
    "message": "Something exploded",
    "code": 500,
    "data": null,
    "trace": ["…", "…"]
}
```

Notes
-----

* The renderer merges the action's primary payload with any auxiliary payload contributed by extensions (e.g. `pagination`, `links`). Conflicting keys are last-write-wins, with the action's `data` taking precedence.
* The HTTP status code on the response is taken from `Result::getCode()`. Override it from your action by calling `$this->getResult()->setCode(...)` before returning.
