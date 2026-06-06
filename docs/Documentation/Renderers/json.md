JSON renderer
=============

`CakeDC\Api\Service\Renderer\JsonRenderer` returns a flat JSON response without the JSend envelope. Use it when you want the action's payload to be the response, with no `status`/`data` wrapper.

Content type: `application/json`.

Enable
------

```php
'Api' => [
    'renderer' => 'CakeDC/Api.Json',
],
```

Or per service:

```php
public ?string $rendererClass = 'CakeDC/Api.Json';
```

Success response
----------------

The renderer JSON-encodes the merged result data and extension payload directly. Where `JSend` would wrap a list in `{"status":"success","data":[…]}`, `Json` emits just `[…]` (or `{…}` for a single object), plus any extension-contributed keys at the top level.

`GET /api/blogs/1`

```json
{
    "id": 1,
    "name": "alex",
    "description": "alex blog"
}
```

`GET /api/blogs` (with `Paginate` extension):

```json
{
    "data": [
        {"id": 1, "name": "alex"},
        {"id": 2, "name": "frenk"}
    ],
    "pagination": {"page": 1, "limit": 2, "pages": 12, "count": 23}
}
```

The HTTP status code comes from `Result::getCode()` (default `200`). Debug mode pretty-prints the JSON (`JSON_PRETTY_PRINT`).

Error response
--------------

Errors are returned as a single `error` object:

```json
{
    "error": {
        "code": 422,
        "message": "Validation failed",
        "validation": {
            "name": {"_required": "This field is required"}
        }
    }
}
```

With debug mode on, the `error` object also carries a `trace` array.

When to use
-----------

Pick `Json` over `JSend` when:

* Your clients prefer the resource to *be* the response (REST purist).
* You're proxying to another system that already wraps responses.
* You want a smaller, less opinionated payload.

For everything else, the default `JSend` renderer gives a more consistent client experience.
