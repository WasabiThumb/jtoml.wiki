# Arrays
The ``TomlArray`` interface is a representation of a TOML
[array](https://toml.io/en/v1.0.0#array), which is a random access sequential
collection of TOML [values](../Values.md). The canonical ``TomlArray`` implementation is
analogous to an ``ArrayList<TomlValue>``. A new mutable array can be created through
``TomlArray#create()``.

## Example (Basic)
```toml
array = [ 5, 6, 7,
    8, 9, 10 ]
```
```java
TomlArray array = table.get("array")
    .asArray();

array.size(); // 6
array.get(3); // TomlPrimitive[type = INTEGER, value = 8]

array.add(11);
array.size(); // 7
array.get(6); // TomlPrimitive[type = INTEGER, value = 11]
```


## Example (Array of Tables)
```toml
[[array]]
foo = "bar"

[[array]]
foo = "baz"
```
```java
TomlArray array = table.get("array")
    .asArray();

array.size(); // 2

TomlTable table2 = array.get(1)
    .asTable();

table2.get("foo"); // TomlPrimitive[type = STRING, value = baz]
```
