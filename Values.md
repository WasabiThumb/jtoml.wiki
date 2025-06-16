# Values
The ``TomlValue`` interface is the supertype for all TOML
data structures. That is to say
[primitives](Values/Primitives.md),
[arrays](Values/Arrays.md),
[tables](Values/Tables-and-Keys.md) and
[documents](Values/Documents.md).
This page details the shared API between each
of these types. For more details about a specific type,
refer to its dedicated page.

## Value Casts
Values should not be explicitly cast. The interface
provides narrowing methods that must be used instead.

- ``isPrimitive`` / ``asPrimitive``
- ``isArray`` / ``asArray``
- ``isTable`` / ``asTable``

A value will always be a member of exactly 1 of these
categories, for which it will return true/succeed. For
all other categories, it will return false/throw.

```java
// ✅ Do this:
if (value.isPrimitive()) {
    TomlPrimitive primitive = value.asPrimitive();
}

// ❌ Avoid this:
if (value instanceof TomlPrimitive) {
    TomlPrimitive primitive = (TomlPrimitive) value;
}
```

## Comments
All ``TomlValue``s have a ``#comments()`` method which
provides a mutable ``Comments`` object. For more information,
see [Comments](Comments.md).
