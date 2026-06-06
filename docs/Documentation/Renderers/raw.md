Raw renderer
============

`CakeDC\Api\Service\Renderer\RawRenderer` writes the action's payload to the response as plain text, with no encoding or wrapping. Useful for debugging, plain-text endpoints, or actions that already produce a serialized string.

Content type: `text/plain`.

Enable
------

```php
'Api' => [
    'renderer' => 'CakeDC/Api.Raw',
],
```

Or per service:

```php
public ?string $rendererClass = 'CakeDC/Api.Raw';
```

Success response
----------------

* Scalars are cast to string and written directly.
* Arrays and objects are printed via PHP's `print_r()`.

Example: an action returning `'pong'`:

```
pong
```

Example: an action returning `['x' => 1, 'y' => 2]`:

```
Array
(
    [x] => 1
    [y] => 2
)
```

Error response
--------------

A plain-text message:

```
Error 422: Validation failed
```

When CakePHP debug mode is enabled, the stack trace is appended.

Caveats
-------

* Output is not machine-friendly. Don't use this renderer for JSON-consuming clients.
* No CORS or content-negotiation headers are added by the renderer itself — those come from the `Cors` extension (or your own middleware).
