The ``PlainTextTomlSerializer`` is included in the main ``jtoml`` artifact
and simply defers to ``readFromString``/``writeToString``. This is useful for code
deduplication and to ensure that
[service loading](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html) is working as intended.

## Example
```java
JToml toml = JToml.jToml();

// identical
text = toml.writeToString(table);
text = toml.serialize(String.class, table);

// identical
table = toml.readFromString(text);
table = toml.deserialize(String.class, text);
```
