API Plugin for CakePHP
======================

[![Bake Status](https://api.travis-ci.com/CakeDC/cakephp-api.png?branch=master)](https://travis-ci.com/CakeDC/cakephp-api)
[![Downloads](https://poser.pugx.org/CakeDC/cakephp-api/d/total.png)](https://packagist.org/packages/CakeDC/cakephp-api)
[![Latest Version](https://poser.pugx.org/CakeDC/cakephp-api/v/stable.png)](https://packagist.org/packages/CakeDC/cakephp-api)
[![License](https://poser.pugx.org/CakeDC/cakephp-api/license.svg)](https://packagist.org/packages/CakeDC/cakephp-api)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/CakeDC/cakephp-api/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/CakeDC/cakephp-api/?branch=master)
[![Code Coverage](https://scrutinizer-ci.com/g/CakeDC/cakephp-api/badges/coverage.png?b=master)](https://scrutinizer-ci.com/g/CakeDC/cakephp-api/?branch=master)

The **CakePHP-API** plugin exposes a versioned, service-oriented REST API in your CakePHP application in a few lines of code. It ships with full CRUD over any ORM Table, pluggable renderers (JSend / JSON / XML / Raw / File / Flysystem), HATEOAS, pagination, sorting, filtering, CORS, JWT / Token / Form / Session authentication delegated to `cakephp/authentication`, and RBAC delegated to `cakephp/authorization`.

Features
--------

* **Service → Action architecture** with a documented event lifecycle (`Action.beforeProcess` → `onAuth` → `beforeValidate` → `beforeExecute` → `afterProcess`).
* **Auto-CRUD** for any ORM Table via `FallbackService`; explicit `CrudService` / `NestedCrudService` bases for custom resources.
* **Two-level nested resources** (e.g. `/api/blogs/{id}/posts`).
* **Bulk endpoints** — `bulkAdd` / `bulkEdit` / `bulkDelete` via `CollectionExtension`.
* **Self-description** of resources via `OPTIONS` → `CrudDescribeAction`.
* **URL versioning** (`/api/v1/...`) with a per-version config cascade.
* **Pluggable extensions**: `Cors`, `Sort` / `ExtendedSort`, `Paginate` / `CursorPaginate`, `Filter`, `CrudHateoas`, `CrudRelations`, `CrudAutocompleteList`, `Nested`, plus service-level `Log`, `OptionsHandler`, and `Collection`.
* **Pluggable renderers**: `JSend` (default), `Json`, `Xml`, `Raw`, `File`, `Flysystem`.
* **PSR-7 middleware pipeline** assembled from declarative config, with optional `cakephp/container` dependency injection for services and actions.
* **Auth**: Session, Form, Token (`api_token`), and JWT (HS512) authenticators wired in `ApiInitializer`. RBAC via `ApiRbac` and a config file of role / service / action / method rules.

Versions and branches
---------------------

| CakePHP | CakeDC API Plugin | Tag    | Notes    |
| :-----: | :---------------: | :----: | :------- |
| 5.0     | [10.x-cake5.0](https://github.com/cakedc/cakephp-api/tree/10.x-cake5.0) | 10.0.0 | current  |
| 4.3     | [9.x-cake4.3](https://github.com/cakedc/cakephp-api/tree/9.x-cake4.3)   | 9.0.1  | stable   |
| 4.0     | [8.x](https://github.com/cakedc/cakephp-api/tree/8.x)                  | 8.0.14 | stable   |
| ^3.7    | [master](https://github.com/cakedc/cakephp-api/tree/master)            | 7.0.0  | stable   |
| ^3.7 <4.0 | [7.x](https://github.com/cakedc/cakephp-api/tree/7.x)                | 7.1.0  | stable   |
| 3.6     | [6.x](https://github.com/cakedc/cakephp-api/tree/6.x)                  | 6.0.1  | stable   |
| 3.5     | [5.x](https://github.com/cakedc/cakephp-api/tree/5.0.0)                | 5.0.0  | stable   |
| 3.4     | [4.x](https://github.com/cakedc/cakephp-api/tree/4.0.0)                | 4.0.0  | stable   |
| 3.3     | [3.x](https://github.com/cakedc/cakephp-api/tree/3.3)                  | 3.3    | stable   |

Requirements (10.x)
-------------------

* CakePHP 5.0+
* PHP 8.1+
* [cakedc/users](https://github.com/CakeDC/users) ^12.0

The plugin transitively depends on `cakephp/authentication` and `cakephp/authorization`; both must be loaded in your application.

Quick start
-----------

```bash
composer require cakedc/cakephp-api
```

```php
// src/Application.php
public function bootstrap(): void
{
    parent::bootstrap();

    $this->addPlugin('CakeDC/Users');
    $this->addPlugin('Authentication');
    $this->addPlugin('Authorization');
    $this->addPlugin('CakeDC/Api', ['bootstrap' => true, 'routes' => true]);
}
```

Copy the default RBAC permissions template (the shipped default grants public access — **edit before deploying**):

```bash
cp vendor/cakedc/cakephp-api/config/api_permissions.php.default config/api_permissions.php
```

With nothing else configured, `/api/{table}` exposes full CRUD for every table in your app via `FallbackService`. See the [Installation guide](docs/Documentation/installation.md) and [Overview](docs/Documentation/overview.md) for the next steps.

Documentation
-------------

Full documentation lives in [docs/home.md](docs/home.md):

* [Overview](docs/Documentation/overview.md) — request lifecycle and core concepts
* [Installation](docs/Documentation/installation.md) · [Configuration](docs/Documentation/configuration.md)
* [Services](docs/Documentation/services.md) · [Actions](docs/Documentation/actions.md) · [CRUD](docs/Documentation/crud.md) · [Collections](docs/Documentation/collections.md)
* [Extensions](docs/Documentation/extensions.md) · [Renderers](docs/Documentation/renderers.md) · [Request parsers](docs/Documentation/parsers.md)
* [Middleware](docs/Documentation/middleware.md) · [Dependency Injection](docs/Documentation/di.md) · [Events reference](docs/Documentation/events.md)
* [Authentication & Authorization](docs/Documentation/auth.md) · [Auth actions](docs/Documentation/Auth/actions.md) · [JWT](docs/Documentation/Auth/jwt.md)

Support
-------

For bugs and feature requests, please use the [issues](https://github.com/CakeDC/cakephp-api/issues) section of this repository.

Commercial support is also available, [contact us](http://cakedc.com/contact) for more information.

Contributing
------------

This repository follows the [CakeDC Plugin Standard](http://cakedc.com/plugin-standard). If you'd like to contribute new features, enhancements or bug fixes to the plugin, please read our [Contribution Guidelines](http://cakedc.com/contribution-guidelines) for detailed instructions.

License
-------

Copyright 2016 - 2024 Cake Development Corporation (CakeDC). All rights reserved.

Licensed under the [MIT](http://www.opensource.org/licenses/mit-license.php) License. Redistributions of the source code included in this repository must retain the copyright notice found in each file.
