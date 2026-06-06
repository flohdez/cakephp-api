XML renderer
============

`CakeDC\Api\Service\Renderer\XmlRenderer` serializes the action's payload as XML.

Content type: `application/xml`.

Enable
------

```php
'Api' => [
    'renderer' => 'CakeDC/Api.Xml',
],
```

Or per service:

```php
public ?string $rendererClass = 'CakeDC/Api.Xml';
```

Encoding rules
--------------

The renderer wraps the result in a `<data>` root element and walks the structure recursively:

* Associative arrays / objects → `<object><property name="...">…</property></object>`
* Numerically-indexed arrays → `<array><row key="0">…</row><row key="1">…</row></array>`
* `\DateTimeInterface` values → ISO-8601 strings.
* Scalars → text nodes.

Success response
----------------

`GET /api/blogs/1`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<data>
    <object>
        <property name="id">1</property>
        <property name="name">alex</property>
        <property name="description">alex blog</property>
        <property name="created">2024-06-06T10:08:39+00:00</property>
    </object>
</data>
```

`GET /api/blogs?limit=2`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<data>
    <array>
        <row key="0"><object>…</object></row>
        <row key="1"><object>…</object></row>
    </array>
    <pagination>
        <property name="page">1</property>
        <property name="limit">2</property>
        <property name="pages">12</property>
        <property name="count">23</property>
    </pagination>
</data>
```

Error response
--------------

```xml
<?xml version="1.0" encoding="UTF-8"?>
<data>
    <error>
        <code>422</code>
        <message>Validation failed</message>
        <validation>
            <object>
                <property name="name">
                    <object>
                        <property name="_required">This field is required</property>
                    </object>
                </property>
            </object>
        </validation>
    </error>
</data>
```

A `<trace>` element is added when CakePHP debug mode is on.

Notes
-----

* The HTTP status code on the response comes from `Result::getCode()`.
* The renderer does not strip HTML/XML-unsafe characters in keys — sanitize input field names if they're attacker-controlled.
