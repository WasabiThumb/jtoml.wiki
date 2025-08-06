The ``ReflectTomlSerializer`` is included in the ``jtoml-serializer-reflect`` artifact
and uses [reflection](https://www.oracle.com/technical-resources/articles/java/javareflection.html)
to convert tables to/from user-defined Java types.

**Due to the design of the [Serializer API](Serialization-API), the terms ``serialize``
and ``deserialize`` are swapped relative to the common convention in this case.
It is helpful to think of "serialization" as the ``TomlTable => ?`` process, and "deserialization" as the ``? => TomlTable`` process.**

---

## POJOs
The reflect serializer can read & write to fields declared on Java objects.
For safety, this is limited to objects marked as TomlSerializable.
This is so that fields in parent classes which are not marked for serialization
remain untouched.

In order for serialization to work, the serializable type must have a
primary (no args) constructor.

```java
class Data implements TomlSerializable {
    String text;
    int number;
    double[] floats;
}
```
```java
JToml toml = JToml.jToml();

// Serialization
TomlTable table = toml.readFromString("""
    text = 'hello world!'
    number = 42
    floats = [ 3.14159, 2.71828 ]
""");
Data data = toml.serialize(Data.class, table);

// Deserialization
Data data = new Data();
data.text = "hello world!";
data.number = 42;
data.floats = new double[] { 3.14159, 2.71828 };
TomlTable table = toml.deserialize(Data.class, data);
```

## Records (Java 14+)
The reflect serializer uses feature tests to enable [record](https://openjdk.org/jeps/395)
support in supported VMs. Record serialization works very similar to POJO serialization,
though the ``TomlSerializable`` marker is not required or encouraged as records may not have
any serializable supertypes.

```java
record Data(
    String text,
    int number,
    double[] floats
) { }
```

Such a class can then be serialized/deserialized exactly as shown above.

---

## Comment Integration
The reflect serializer supports special annotations for seamless integration
with the [comments](Comments) system. These comments may be placed on a serializable
POJO/record or any of its fields/components:
- ``@Comment.Pre``: Places a comment on the line before an element (repeatable)
- ``@Comment.Inline``: Places a comment on the same line as an element
- ``@Comment.Post``: Places a comment on the line after an element (repeatable)

### Example
```java
@Comment.Pre("Some awesome data")
record Data(
    @Comment.Inline("This is some text")
    String text,

    @Comment.Pre("Here comes a number")
    int number,

    @Comment.Post("Those were some floats")
    double[] floats
) { }
```

---

## Custom Keys
By default, the TOML key each field or record component is serialized to/from is inferred from the name
of the field. However, you may wish to choose a different name. This is especially the case where
Java and TOML's naming conventions differ. For example:
```java
record InfoHolder(
    @Key("some-info")
    String someInfo
) { }
```
