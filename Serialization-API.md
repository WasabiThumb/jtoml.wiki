The serialization API provides a single abstraction
to manage all of the [serializers](Serializers) present
on the classpath. This allows seamless, type-safe
conversion between a TomlTable and any supported type.
The ``JToml`` instance options are respected when
appropriate.

## Serialization
```java
JToml toml = JToml.jToml();

// Identical to #writeToString()
String string = toml.fromToml(String.class, table);

// Requires jtoml-serializer-gson
JsonObject json = toml.fromToml(JsonObject.class, table);
```

## Deserialization
```java
JToml toml = JToml.jToml();

// Identical to #readFromString()
TomlTable table1 = toml.toToml(String.class, string);

// Requires jtoml-serializer-gson
TomlTable table2 = toml.toToml(JsonObject.class, json);
```
