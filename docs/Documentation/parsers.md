Request parsers
===============

A **request parser** turns the incoming HTTP request into the flat key/value array that an Action consumes through `$this->getData()`. The plugin ships one parser — `FormParser` — and lets you swap in your own per service or globally.

Built-in parser
---------------

### `FormParser` (`CakeDC/Api.Form`)

Default. Reads input based on the HTTP verb:

| Verb | Source |
| ---- | ------ |
| `POST`, `PUT` | `$request->getData()` — parsed body (form-encoded or JSON, decoded by `BodyParserMiddleware`). |
| Anything else (`GET`, `DELETE`, …) | `$request->getQuery()` — query string. |

Always returns `true` from `request()` (no early rejection).

`BodyParser` handles JSON bodies automatically, so a `POST` with `Content-Type: application/json` and body `{"name":"alex"}` becomes `['name' => 'alex']` from the action's perspective.

Selecting a parser
------------------

Globally, via `config/api.php`:

```php
'Api' => [
    'parser' => 'CakeDC/Api.Form',
],
```

The alias resolves through the standard plugin namespace: `CakeDC/Api.<Name>` → `CakeDC\Api\Service\RequestParser\<Name>Parser`.

Per service, set the `parserClass` property:

```php
class ExportsService extends Service
{
    public ?string $parserClass = 'App.Csv';
}
```

Writing a custom parser
-----------------------

Extend `BaseParser` and implement two methods:

```php
namespace App\Service\RequestParser;

use CakeDC\Api\Service\RequestParser\BaseParser;

class CsvParser extends BaseParser
{
    public function getParams(): array
    {
        $request = $this->_service->getRequest();
        $body = (string)$request->getBody();
        $rows = array_map('str_getcsv', explode("\n", trim($body)));
        $headers = array_shift($rows) ?? [];

        return ['records' => array_map(
            fn ($row) => array_combine($headers, $row),
            $rows,
        )];
    }

    public function request(): bool
    {
        return true; // return false to short-circuit dispatch
    }
}
```

| Method | Purpose |
| ------ | ------- |
| `getParams(): array` | Build the input array exposed to the Action via `getData()`. Called once per request, lazily. |
| `request(): bool` | Hook to inspect the request before dispatch. Return `false` to abort (the dispatcher treats this as an immediate failure). |

The parser is constructed with the owning `Service` instance; reach the underlying request via `$this->_service->getRequest()`.

Register the parser
-------------------

Reference it from config in plugin-alias notation:

```php
'Api' => [
    'parser' => 'App.Csv',
],
```

Or scope it to a single service:

```php
public ?string $parserClass = 'App.Csv';
```

When to write one
-----------------

* You need to accept a format that `BodyParserMiddleware` doesn't decode (CSV, MessagePack, binary frames, …).
* You want to canonicalize input — e.g. flatten nested filter syntax (`filter[name][like]=x`) into `name$like=x` before extensions read it.
* You're consuming a fixed-schema upstream payload (a webhook, a third-party callback) and want validation to happen before the action runs.

For everything else — JSON bodies, form posts, query strings — the default `FormParser` is sufficient.
