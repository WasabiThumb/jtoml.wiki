The ``GsonTomlSerializer`` is included in the ``jtoml-serializer-gson`` artifact
and depends on the [``google/gson``](https://github.com/google/gson) API to read/write
JSON objects. This can be used to convert from JSON to TOML and back, in order to
implement config migration for example.

JSON can be converted to TOML losslessly as TOML has an effective analogue for each
JSON primitive, however the same is not true for the reverse. The TOML date-time types are stringified in this case.

## Example
```toml
[[tables]]
hello = "world"

[[tables]]
goodbye = "space"
```
```json
{
    "tables": [
        { "hello": "world" },
        { "goodbye": "space" }
    ]
}
```
```java
JToml toml = JToml.jToml();

// Convert TOML to JSON
JsonObject object = toml.serialize(JsonObject.class, table);

// Convert JSON to TOML
TomlTable table = toml.deserialize(JsonObject.class, object);
```
