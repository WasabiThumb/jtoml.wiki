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
String string = toml.serialize(String.class, table);

// Requires jtoml-serializer-gson
JsonObject json = toml.serialize(JsonObject.class, table);
```

## Deserialization
```java
JToml toml = JToml.jToml();

// Identical to #readFromString()
TomlTable table1 = toml.deserialize(String.class, string);

// Requires jtoml-serializer-gson
TomlTable table2 = toml.deserialize(JsonObject.class, json);
```
