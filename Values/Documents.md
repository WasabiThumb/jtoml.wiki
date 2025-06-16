# Documents
A ``TomlDocument`` is defined as the top-level [table](Tables-and-Keys.md) in a
TOML file. It additionally stores
[round-tripping metadata](https://github.com/WasabiThumb/jtoml/blob/master/internals/src/main/java/io/github/wasabithumb/jtoml/document/TomlDocumentImpl.java#L18)
such as if the source document contained
a byte-order mark. This metadata is not currently exposed, thus the
``TomlTable`` supertype is "identical" to ``TomlDocument`` and should be preferred when
the top-level guarantee of ``TomlDocument`` is not important.

Copying a ``TomlDocument`` using ``TomlTable#copyOf`` will ignore the stored
metadata, effectively converting it to a normal table.

## Example
```java
String src = "a.b = 0xC";

// Read the document
TomlDocument doc = JToml.jToml()
    .readFromString(src);

// May downcast to TomlTable
TomlTable docView = doc;

// May copy to TomlTable
TomlTable docCopy = TomlTable.copyOf(doc);
```
