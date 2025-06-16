# Tables and Keys
## Tables
The ``TomlTable`` interface is a representation of a TOML
[table](https://toml.io/en/v1.0.0#table) or
[inline table](https://toml.io/en/v1.0.0#inline-table).
The canonical implementation is a tree-backed
[``TomlKey``](#keys) to [``TomlValue``](../Values.md) map.
This means that entries are sorted depth-first lexicographically.
A new mutable table can be created through ``TomlTable#create()``.

### Enumeration
To iterate over the entries of a table, use ``#keys()``. This returns a set
of all keys which map to a non-table value within the table. For top-level keys, ``#keys(false)`` may be used. The keys returned by *this* method are always 1 part long, and may map to tables even if they are empty. Example:
```toml
[a]
b = "foo"
c.d = [ "bar" ]
e = { }
f = { g = "hi" }
```
```java
a = table.get("a").asTable();
a.keys();                    // b, c.d, f.g
a.keys(false);               // b, c, e, f
a.get("f").asTable().keys(); // g
```

### Conversion
The ``#toMap()`` helper method may be used to convert any ``TomlTable`` to
an equivalent JCF ``Map<TomlKey, TomlValue>``. This does not preserve key
ordering and is not backed by the original table.

---

## Keys
The ``TomlKey`` interface is a rich representation of a TOML
[key](https://toml.io/en/v1.0.0#keys), which uniquely identifies a value in a table.
Each key is comprised of ``size()`` "parts", each representing a run of parsed characters
delimited by the start/end of the key string or by the key separator (``.``). A valid key
is expected to have at least 1 part.

A new ``TomlKey`` may be created in one of two ways:
- ``TomlKey#parse(CharSequence)``
  - Parses the passed string in TOML format, or throws ``IllegalArgumentException`` if      malformed. This is the default mechanism to turn a String into a TOML key, and is used  internally by any helper which takes a String in place of a ``TomlKey``.
- ``TomlKey#literal(CharSequence...)``
  - Wraps the passed list of parts into a TOML key without performing any parsing.
    This may be used to create an empty key by simply passing 0 parts; this is not
    explicitly supported.

Keys may be joined via ``TomlKey#join(TomlKey...)`` and split
via ``TomlKey#slice(int, int)``.

### Examples
```java
TomlKey key = TomlKey.parse("a.b.'c.d'");
key.size(); // 3
key.get(0); // a
key.get(1); // b
key.get(2); // c.d
```

```java
TomlKey key = TomlKey.literal("a.b", "c", "d");
key.size(); // 3
key.get(0); // a.b
key.get(1); // c
key.get(2); // d
```
