Events reference
================

The plugin's dispatch pipeline emits events at well-defined points so extensions, services, and actions can hook in without subclassing core code. This page is a single-source reference of every event the plugin dispatches, in the order they fire, with their payload shape and stoppability.

How events are dispatched
-------------------------

Services and Actions implement `EventDispatcherInterface`. Events are dispatched with the dispatcher as the subject and a payload array. Listeners receive a `Cake\Event\EventInterface` and the dispatcher injects payload values as additional parameters (Cake's standard convention).

```php
$event = $this->dispatchEvent('Action.afterProcess', ['result' => $result]);
```

To listen, implement `EventListenerInterface::implementedEvents()` on a service / extension / action, or attach a closure via the global event manager.

Stoppable events
----------------

Stoppable events let a listener short-circuit the rest of the pipeline by calling `$event->stopPropagation()` and (optionally) `$event->setResult(...)`. When stopped, the dispatcher uses the listener's result as the final return value of the surrounding method. Some events have a paired `*Stopped` follow-up that fires only when propagation was halted — useful for cleanup or logging.

Service events
--------------

Dispatched from `CakeDC\Api\Service\Service` during the request lifecycle.

| Event | When | Payload | Stoppable | Used by (built-in) |
| ----- | ---- | ------- | :-------: | ------------------ |
| `Service.beforeDispatch` | Right before action resolution. First chance to register routes, intercept the request, or short-circuit. | `[]` (subject is the Service) | yes | `CollectionExtension`, `LogExtension`, `OptionsHandlerExtension` |
| `Service.beforeProcess` | After the Action has been resolved and instantiated, before its `process()` is called. | `['action' => Action]` | yes | — |
| `Service.afterDispatch` | After the response has been prepared, before the renderer writes. | `['result' => Result]` | no | `LogExtension` (timing measurement) |

Action lifecycle events
-----------------------

Dispatched from `CakeDC\Api\Service\Action\Action::process()`, in this order.

| # | Event | Stoppable | Notes |
| - | ----- | :-------: | ----- |
| 1 | `Action.beforeProcess` | yes | First hook; `['action' => $this]`. Stop to skip the rest entirely. |
| 2 | `Action.onAuth` | yes | Action-level auth gate. `AuthenticationExtension` listens here. |
| 3 | `Action.beforeValidate` | yes | If stopped, fires `Action.beforeValidateStopped` and uses the listener's result. |
| 3a | `Action.beforeValidateStopped` | no | Cleanup hook — only when step 3 was stopped. |
| 4 | (calls `validates()`) | — | If it returns `false`, fires `Action.validationFailed` and throws `ValidationException`. |
| 4a | `Action.validationFailed` | no | Logging / metric hook. |
| 5 | `Action.beforeExecute` | yes | If stopped, fires `Action.beforeExecuteStopped`. |
| 5a | `Action.beforeExecuteStopped` | no | Cleanup hook — only when step 5 was stopped. |
| 6 | (calls `execute()` or `action(...)`) | — | Action body. |
| 7 | `Action.afterProcess` | no | `['result' => $result]`. `CrudHateoas` adds `links` here. |

All lifecycle events receive the Action as the event subject (`$event->getSubject()`).

CRUD-specific events
--------------------

Dispatched by `CakeDC\Api\Service\Action\CrudAction` (and its `Crud*Action` subclasses) around ORM operations. Listeners typically mutate the passed-in query, entity, or result.

| Event | Where | Payload | Used by (built-in) |
| ----- | ----- | ------- | ------------------ |
| `Action.Crud.onFindEntities` | `_getEntities()` — building the Index query, before it's executed | `['query' => Query]` | `Sort`, `ExtendedSort`, `Paginate`, `CursorPaginate`, `Filter`, `CrudRelations`, `CrudAutocompleteList`, `Nested` |
| `Action.Crud.afterFindEntities` | After the Index query runs | `['entities' => ResultSet]` (plus pagination state on the result) | `Paginate`, `CursorPaginate` (emit metadata) |
| `Action.Crud.onFindEntity` | `_getEntity()` — building the View / Edit / Delete query | `['query' => Query]` | `CrudRelations`, `Nested` |
| `Action.Crud.onPatchEntity` | `_patchEntity()` — after `Table::patchEntity`, before save | `['entity' => EntityInterface, 'data' => array, 'options' => array]` | `Nested` (sets parent FK) |

Auth-specific events
--------------------

Dispatched by the bundled Auth actions (`LoginAction`, `RegisterAction`, `JwtLoginAction`, `JwtSocialLoginAction`) and by `cakedc/users` integration code.

| Event | Where | Payload | Used by (built-in) |
| ----- | ----- | ------- | ------------------ |
| `Action.Auth.onLoginFormat` | `LoginAction::_afterIdentifyUser()` after a successful identify | `['user' => array]` | `UserFormattingExtension` (strips `created`, `modified`, `is_superuser`) |
| `Action.Auth.onRegisterFormat` | `RegisterAction::_afterRegister()` after a successful registration | `['user' => EntityInterface]` | `UserFormattingExtension` |
| `Action.Auth.onAuthentication` | `AuthenticationExtension` during identity check | `['action' => Action]` | `AuthenticationExtension` (internal) |
| `CakeDC\Users\Plugin::EVENT_BEFORE_REGISTER` | `RegisterAction::execute()` before persisting the new user | `['usersTable' => Table, 'options' => array, 'userEntity' => EntityInterface]` | listeners in `cakedc/users` |
| `CakeDC\Users\Plugin::EVENT_AFTER_REGISTER` | After the user is saved (legacy path, retained for compatibility) | `['user' => EntityInterface]` | listeners in `cakedc/users` |

The legacy `EVENT_BEFORE_LOGIN` / `EVENT_AFTER_LOGIN` constants on `CakeDC\Users\Plugin` are dispatched by `cakedc/users` itself when its login/identification flow is used; the API plugin does not re-emit them.

Hooking in
----------

### From an extension

The standard place to listen. Extensions are loaded through the `Api.Service.*.Action.*.Extension` cascade and are registered as event listeners on the owning action / service.

```php
namespace App\Service\Action\Extension;

use Cake\Event\EventInterface;
use CakeDC\Api\Service\Action\Extension\Extension;

class StampOwnerExtension extends Extension
{
    public function implementedEvents(): array
    {
        return ['Action.Crud.onPatchEntity' => 'stampOwner'];
    }

    public function stampOwner(EventInterface $event, $entity, $data, $options): void
    {
        $entity->user_id = $event->getSubject()->getIdentity()->getIdentifier();
    }
}
```

### From a service

Implement `implementedEvents()` on your Service class — useful for cross-action concerns scoped to one resource.

```php
public function implementedEvents(): array
{
    return [
        'Service.beforeDispatch' => 'beforeDispatch',
        'Action.Crud.onFindEntities' => 'restrictToTenant',
    ];
}
```

### From the global event manager

For app-wide observers (audit logs, metrics):

```php
use Cake\Event\EventManager;

EventManager::instance()->on(
    'Action.afterProcess',
    fn ($event, $result) => Log::info('API call', ['result' => $result])
);
```

Stopping propagation cheat sheet
--------------------------------

```php
public function intercept(EventInterface $event): void
{
    if ($this->shouldShortCircuit($event)) {
        $event->setResult(['cached' => true]);
        $event->stopPropagation();
    }
}
```

If the event is stoppable (see the tables above), `process()` / `dispatch()` will return `$event->getResult()` instead of running the remaining steps.
