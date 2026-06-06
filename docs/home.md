Home
====

The **CakePHP-API** Plugin exposes a versioned, service-oriented REST API in your CakePHP application with minimal boilerplate. It ships with full CRUD over any ORM Table, pluggable renderers (JSend/JSON/XML/Raw/File/Flysystem), HATEOAS, pagination, sorting, filtering, CORS, JWT/Token/Form/Session authentication delegated to `cakephp/authentication`, and RBAC delegated to `cakephp/authorization`.

Requirements
------------

* CakePHP 5.0+
* PHP 8.1+
* [cakedc/users](https://github.com/CakeDC/users) ^12.0
* [cakephp/authentication](https://github.com/cakephp/authentication) (transitive)
* [cakephp/authorization](https://github.com/cakephp/authorization) (transitive)

Older CakePHP versions are supported on different branches — see the version matrix in the [README](../README.md).

Documentation
-------------

### Getting started
* [Overview](Documentation/overview.md) — the request lifecycle and core concepts
* [Installation](Documentation/installation.md)
* [Configuration](Documentation/configuration.md)

### Core
* [Services](Documentation/services.md)
* [Actions](Documentation/actions.md)
* [CRUD](Documentation/crud.md)
* [Collections (bulk endpoints)](Documentation/collections.md)
* [Extensions](Documentation/extensions.md)
* [Renderers](Documentation/renderers.md)
* [Request parsers](Documentation/parsers.md)
* [Middleware](Documentation/middleware.md)
* [Dependency Injection](Documentation/di.md)
* [Events reference](Documentation/events.md)

### Auth
* [Authentication & Authorization](Documentation/auth.md)
* [Auth actions (login, register, reset, social)](Documentation/Auth/actions.md)
* [JWT](Documentation/Auth/jwt.md)

### Other
* [Plans / Roadmap](Documentation/plans.md)
