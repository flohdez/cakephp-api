Dependency Injection
====================

Services and Actions can declare constructor dependencies that CakePHP's service container will inject automatically. This avoids manual instantiation of collaborators (repositories, HTTP clients, mailers, etc.) inside action code.

Wiring the container
--------------------

Add `ContainerInjectorMiddleware` to your application's middleware queue. It attaches the container to the request as the `container` attribute, which the plugin uses when constructing Services and Actions.

```php
// src/Application.php
use CakeDC\Api\Middleware\ContainerInjectorMiddleware;
use Cake\Http\MiddlewareQueue;

public function middleware(MiddlewareQueue $middleware): MiddlewareQueue
{
    return $middleware
        // ... your other middlewares ...
        ->add(new ContainerInjectorMiddleware($this->getContainer()));
}
```

Register the middleware **before** the `/api` route scope is dispatched (i.e. before the routing middleware) — otherwise the container attribute won't be set when `ParseApiRequestMiddleware` runs.

How the container is propagated
-------------------------------

1. `ContainerInjectorMiddleware` calls `$request->withAttribute('container', $container)`.
2. `CakeDC\Api\Plugin::services()` calls `setContainer($container)` on the registered `apiParser` middleware (`ParseApiRequestMiddleware`). This ensures the parser has the container even when the request attribute is unavailable in some edge paths.
3. `ParseApiRequestMiddleware`, when it instantiates a Service via `ServiceLocator`, passes the container along.
4. The Service's `buildActionClass()` checks whether the action's constructor declares typed dependencies the container can resolve; if so, the container builds the action; otherwise the action is constructed with the standard `($name, $service, $route, $config, $eventManager)` signature.

Registering services
--------------------

Use the standard CakePHP DI container service-provider pattern in `Application::services()`:

```php
// src/Application.php
use App\Service\InvoiceGenerator;
use Cake\Core\ContainerInterface;

public function services(ContainerInterface $container): void
{
    $container->add(InvoiceGenerator::class)
        ->addArgument(\Cake\ORM\Locator\LocatorAwareTrait::class);
}
```

Then your action can declare the dependency:

```php
namespace App\Service\Action\Invoices;

use App\Service\InvoiceGenerator;
use CakeDC\Api\Service\Action\Action;

class GenerateAction extends Action
{
    public function __construct(
        private InvoiceGenerator $generator,
        string $name,
        $service,
        array $route,
        array $extensions = [],
        $eventManager = null,
    ) {
        parent::__construct($name, $service, $route, $extensions, $eventManager);
    }

    public function execute(): array
    {
        return $this->generator->forCustomer($this->_id);
    }
}
```

The first constructor parameter is what the container resolves; the remaining parameters mirror the base `Action::__construct` signature so the parser can still pass action-specific values.

Notes
-----

* The container is **optional** — if you don't add `ContainerInjectorMiddleware`, services and actions fall back to direct instantiation. Existing actions without typed dependencies keep working as before.
* The same mechanism works for custom **Services**: declare typed constructor parameters and the container resolves them when `ServiceLocator` builds the service.
* For container internals, see the CakePHP docs on the [Service Container](https://book.cakephp.org/5/en/development/dependency-injection.html).
