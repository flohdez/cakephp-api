Services
========

A **Service** is a class that exposes a group of operations (Actions) on a resource. Services live under your app's `App\Service\` namespace (or `App\Service\v1\…` when URL versioning is enabled), or inside a plugin under `<Plugin>\Service\…`.

Built-in service classes
------------------------

| Class | Use when |
| ----- | -------- |
| `CakeDC\Api\Service\Service` (abstract) | You need full control. No Table involvement. |
| `CakeDC\Api\Service\CrudService` (abstract) | The resource maps to an ORM Table and you want REST CRUD. |
| `CakeDC\Api\Service\NestedCrudService` (abstract) | Parent → child nesting (e.g. `/api/blogs/{id}/posts`). |
| `CakeDC\Api\Service\FallbackService` (concrete) | Default. Auto-CRUD for any table, including its `HasMany` children one level deep. |
| `CakeDC\Api\Service\ListingService` (concrete) | Implements `GET /api/list`. |
| `CakeDC\Api\Service\DescribeService` (concrete) | Implements `GET /api/describe/{service}`. |

If no class matches the URL, `Api.ServiceFallback` is used (default: `FallbackService`).

Creating a Service
------------------

```php
namespace App\Service;

use CakeDC\Api\Service\CrudService;

class BlogsService extends CrudService
{
    protected ?string $_table = 'Blogs'; // optional — auto-inflected from class name
}
```

By default this exposes `/api/blogs` with all CRUD verbs handled by the bundled `Crud*Action` classes.

Customization hooks
-------------------

| Property | Purpose |
| -------- | ------- |
| `$_actionsClassMap` | Map action name → action FQCN. Override entries to swap or disable verbs. |
| `$_table` | Table alias for CRUD services. |
| `$_idName` | Primary-key route parameter name (default `'id'`). |
| `$_parentIdName` | Parent key name for nested services. |
| `$_routeExtensions` | Allowed URL extensions (default `['json']`). |
| `$_routePrefix` | Extra path prefix prepended in the service's route scope. |
| `parserClass` | Override `Api.parser` for this service. |
| `rendererClass` | Override `Api.renderer` for this service. |

| Method | Purpose |
| ------ | ------- |
| `initialize()` | Called from the constructor. Use it to register custom routes via `mapAction()`. |
| `loadRoutes()` | Called during dispatch. Override to add bespoke routes that do not fit `mapAction()`. |
| `routerDefaultOptions()` | Returns the default options array used when registering routes. Override to add custom regex constraints. |
| `mapAction($alias, $class, $route)` | Register a non-CRUD action. |

Disabling default CRUD verbs
----------------------------

Override `$_actionsClassMap` to remove a verb. To make a resource read-only:

```php
protected array $_actionsClassMap = [
    'index'    => \CakeDC\Api\Service\Action\CrudIndexAction::class,
    'view'     => \CakeDC\Api\Service\Action\CrudViewAction::class,
    'describe' => \CakeDC\Api\Service\Action\CrudDescribeAction::class,
];
```

Adding custom routes — `mapAction()`
------------------------------------

`mapAction()` is the standard way to add non-CRUD verbs. Inside `initialize()`:

```php
use App\Service\Action\Blogs\StatsAction;
use App\Service\Action\Blogs\FlagAction;

public function initialize(): void
{
    parent::initialize();

    $this->mapAction('stats', StatsAction::class, [
        'method'  => ['GET'],
        'mapCors' => true,
        'path'    => 'stats', // → /api/blogs/stats
    ]);

    $this->mapAction('flag', FlagAction::class, [
        'method'  => ['POST'],
        'mapCors' => true,
        'path'    => ':id/:flag', // → /api/blogs/{id}/{flag}
    ]);
}
```

| Route key | Purpose |
| --------- | ------- |
| `method` | Array of HTTP verbs (`['GET']`, `['POST']`, etc.). |
| `path` | Path relative to the service. Supports route variables (`:id`, `:flag`, …). |
| `mapCors` | When `true`, automatically registers a paired CORS preflight route. |

### Constraining route variables

Override `routerDefaultOptions()` to declare regex patterns for path variables. For `/blogs/:id/:flag` where `flag` must be `spam` or `inappropriate`:

```php
use Cake\Utility\Hash;

public function routerDefaultOptions(): array
{
    return Hash::merge(parent::routerDefaultOptions(), [
        'connectOptions' => [
            'flag' => 'spam|inappropriate',
        ],
    ]);
}
```

Reading route variables from an Action
--------------------------------------

```php
public function execute()
{
    $id   = $this->_id;                       // from :id route param
    $flag = \Cake\Utility\Hash::get($this->getRoute(), 'flag');
    // ...
}
```

Service registry and locator
----------------------------

* `CakeDC\Api\Service\ServiceRegistry` is a static facade around a shared `ServiceLocator`.
* `CakeDC\Api\Service\Locator\ServiceLocator::get($alias, $options)` resolves a service alias to a class. It checks the app namespace first, then each plugin in `Api.serviceLookupPlugins` plus `CakeDC/Api` itself, then falls back to `Api.ServiceFallback`.
* `lookupMode` (`underscore` or `dasherize`) controls how the URL segment is inflected into a class name.

Versioning
----------

When `Api.useVersioning` is `true`:

* URLs become `/api/v1/{service}/…` (prefix configurable via `Api.versionPrefix`).
* The version is interleaved into the namespace: `App\Service\v1\BlogsService`.
* The config cascade gains a per-version layer between `default` / service-name and the rest (see [configuration.md](configuration.md)).

ListingService and DescribeService
----------------------------------

* `GET /api/list` → `ListingService` enumerates every `App\Model\Table\*.php` and returns the list of available auto-CRUD endpoints.
* `GET /api/describe/{service}` → `DescribeService` introspects a Service's Table and returns its schema, validators, associations, and HATEOAS links. For CRUD services this is exposed as the `OPTIONS /api/{resource}` verb (`CrudDescribeAction`).
