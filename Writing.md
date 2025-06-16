# Writing
The ``JToml`` interface exposes 3 primary writing
methods for [strings](#strings),
[streams](#streams) and [writers](#writers) respectively. Some convenience overloads are also provided.

See [Tables and Keys](Values/Tables-and-Keys.md) for a full overview of the
``TomlTable`` API.

---

## Strings
Example of writing a TOML table to a string:
```java
JToml toml = JToml.jToml();
String string = toml.writeToString(table);
```

---

## Streams
Example of writing a TOML table to a stream:
```java
JToml toml = JToml.jToml();
try (OutputStream stream = getStream()) {
    toml.write(stream, table);
} catch (TomlIOException e) {
    // Underlying stream raised an exception,
    // use #getCause() to unwrap
}
```

---

## Writers
Example of writing a TOML table to a writer:
```java
JToml toml = JToml.jToml();
try (OutputStream stream = getStream();
     Writer writer = new OutputStreamWriter(stream, StandardCharsets.UTF_8)
) {
    toml.write(writer, table);
} catch (TomlIOException e) {
    // Underlying writer raised an exception,
    // use #getCause() to unwrap
}
```
### ⚠️ NOTE ⚠️
JToml cannot control the character encoding when using
this method, which, per the TOML specification, must
always be UTF-8. Care should be taken to ensure
that the Writer uses UTF-8, as shown above.

---

## Files / Paths
These are convenience overloads for the [stream](#streams)
API.
```java
JToml toml = JToml.jToml();
try {
    // Using a File
    doc = toml.write(new File("example.toml"), table);

    // Using a Path (Java 11+)
    doc = toml.write(Path.of("example.toml"), table);
} catch (TomlIOException e) {
    // Underlying filesystem raised an exception,
    // use #getCause() to unwrap
}
```
