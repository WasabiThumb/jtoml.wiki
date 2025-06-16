# Reading
The ``JToml`` interface exposes 3 primary reading
methods for [strings](#strings),
[streams](#streams) and [readers](#readers) respectively. Some convenience overloads are also provided.

See [Documents](Values/Documents.md) for a full overview of the
``TomlDocument`` API.

---

## Strings
Example of reading a TOML document from a string:
```java
String string = "a.b.c = 'def'";
JToml toml = JToml.jToml();
TomlDocument doc = toml.readFromString(string);
```

---

## Streams
Example of reading a document from a stream:
```java
JToml toml = JToml.jToml();
TomlDocument doc;
try (InputStream stream = getStream()) {
    doc = toml.read(stream);
} catch (TomlIOException e) {
    // Underlying stream raised an exception,
    // use #getCause() to unwrap
} catch (TomlException e) {
    // Parsing error
}
```

---

## Readers
Example of reading a document from a reader:
```java
JToml toml = JToml.jToml();
TomlDocument doc;
try (InputStream stream = getStream();
     Reader reader = new InputStreamReader(stream, StandardCharsets.UTF_8)
) {
    doc = toml.read(reader);
} catch (TomlIOException e) {
    // Underlying reader raised an exception,
    // use #getCause() to unwrap
} catch (TomlException e) {
    // Parsing error
}
```
### ⚠️ NOTE ⚠️
JToml cannot verify/enforce the character encoding when
using this method, which, per the TOML specification, must
always be UTF-8. Care should be taken to ensure
that the Reader uses UTF-8, as shown above.

---

## Files / Paths
These are convenience overloads for the [stream](#streams)
API.
```java
JToml toml = JToml.jToml();
TomlDocument doc;
try {
    // Using a File
    doc = toml.read(new File("example.toml"));

    // Using a Path (Java 11+)
    doc = toml.read(Path.of("example.toml"));
} catch (TomlIOException e) {
    // Underlying filesystem raised an exception,
    // use #getCause() to unwrap
} catch (TomlException e) {
    // Parsing error
}
```