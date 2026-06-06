Renderers
=========

A **Renderer** takes the `Result` returned by an Action and writes it into the HTTP response. The plugin ships six renderers and you can register your own.

Selecting a renderer
--------------------

Globally — in `config/api.php`:

```php
'Api' => [
    'renderer' => 'CakeDC/Api.JSend', // default
],
```

Per-service — set the `rendererClass` property:

```php
class FilesService extends Service
{
    public ?string $rendererClass = 'CakeDC/Api.Flysystem';
}
```

Aliases use the standard CakePHP plugin notation; `CakeDC/Api.<Name>` resolves to `CakeDC\Api\Service\Renderer\<Name>Renderer`.

Built-in renderers
------------------

| Alias | Class | Content-Type | Use when |
| ----- | ----- | ------------ | -------- |
| `CakeDC/Api.JSend` | [`JSendRenderer`](Renderers/jsend.md) | `application/json` | Default. Returns a consistent envelope (`status`, `data`, `message`, `code`, …) per the [JSend](https://github.com/omniti-labs/jsend) spec. |
| `CakeDC/Api.Json` | [`JsonRenderer`](Renderers/json.md) | `application/json` | You want a flatter JSON shape without the JSend envelope. |
| `CakeDC/Api.Xml` | [`XmlRenderer`](Renderers/xml.md) | `application/xml` | The client speaks XML. |
| `CakeDC/Api.Raw` | [`RawRenderer`](Renderers/raw.md) | `text/plain` | Debugging or text-only responses. |
| `CakeDC/Api.File` | `FileRenderer` | from file metadata | Stream a file from local disk via `Response::withFile()`. |
| `CakeDC/Api.Flysystem` | `FlysystemRenderer` | from Flysystem metadata | Stream a file from a Flysystem filesystem. See below. |

All renderers extend `BaseRenderer`, which exposes:

* `accept()` — return `true` if the renderer can handle the current request (used for content negotiation).
* `response(Result $result)` — write the success response.
* `error(Exception $e)` — write an error response.

Error rendering automatically includes a stack trace when CakePHP debug mode is enabled.

The `File` renderer
-------------------

Returns the contents of a local file. The action's result is expected to provide a `path` (and optional `name` for the `Content-Disposition` filename):

```php
public function execute()
{
    return [
        'path' => WWW_ROOT . 'exports/report.pdf',
        'name' => 'report.pdf', // optional download filename
    ];
}
```

The `Flysystem` renderer
------------------------

Streams a file from a [Flysystem](https://flysystem.thephpleague.com/) filesystem:

```php
public function execute()
{
    /** @var \League\Flysystem\FilesystemOperator $fs */
    $fs = $this->fs; // your Flysystem instance

    return [
        'filesystem' => $fs,
        'path'       => 'invoices/2024/01.pdf',
        'name'       => 'january-invoice.pdf',
    ];
}
```

The renderer sets `Content-Type`, `Content-Disposition`, `Cache-Control`, `Date`, `Last-Modified`, and `Expires` headers. `Cache-Control max-age` and `Expires` are derived from `Api.Flysystem.expire` (default `'+1 day'`). On a missing file the renderer returns 404; on other failures it logs the exception and returns the exception's HTTP code (or 500).

Writing a custom renderer
-------------------------

Extend `BaseRenderer`:

```php
namespace App\Service\Renderer;

use CakeDC\Api\Service\Renderer\BaseRenderer;
use CakeDC\Api\Service\Action\Result;

class CsvRenderer extends BaseRenderer
{
    public function response(Result $result = null): bool
    {
        $rows = $result?->getData() ?? [];
        $body = ''; // build CSV
        $this->_service->setResponse(
            $this->_service->getResponse()
                ->withType('text/csv')
                ->withStringBody($body)
        );
        return true;
    }

    public function error(\Exception $e): bool
    {
        // ...
        return true;
    }
}
```

Then reference it from `Api.renderer` (or a service's `rendererClass`) as `'App.Csv'`.
