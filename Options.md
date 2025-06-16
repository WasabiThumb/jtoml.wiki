# Options
Options may be passed when creating ``JToml`` instances
using the ``#jToml(JTomlOptions)`` static factory method.
For example:

```java
JToml toml = JToml.jToml(JTomlOptions.builder()
    .set(JTomlOption.LINE_SEPARATOR, LineSeparator.LF)
    .build()
);
// Documents serialized by this instance
// will always use Unix-style line endings
```

## 👁️ Read Options

### ``TIME_ZONE``
|                                       Type                                        | Default |
|:---------------------------------------------------------------------------------:|:-------:|
| [ZoneOffset](https://docs.oracle.com/javase/8/docs/api/java/time/ZoneOffset.html) | ``UTC`` |

Time zone to use when coercing between local date-times and offset date-times such that an offset field must be populated. Does not
change the actual value mapped to any given key.

---

### ``READ_BOM``
|                                                                     Type                                                                      |  Default  |
|:---------------------------------------------------------------------------------------------------------------------------------------------:|:---------:|
| [OrderMarkPolicy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/OrderMarkPolicy.html) | ``NEVER`` |

Determines whether a BOM should be read.
The default value is motivated by [RFC 3629](https://datatracker.ietf.org/doc/html/rfc3629):
> A protocol SHOULD forbid use of U+FEFF as a signature for those
> textual protocol elements that the protocol mandates to be always
> UTF-8, the signature function being totally useless in those cases.

---

### ``EXTENSION_GUARD``
|    Type     | Default  |
|:-----------:|:--------:|
| ``boolean`` | ``true`` |

If true, static extension is prohibited via throwing of
``TomlExtensionException``. This is required for the parser
to be fully TOML compliant.

---

### ``READ_COMMENTS``
|    Type     | Default  |
|:-----------:|:--------:|
| ``boolean`` | ``true`` |

If true, comments will be stored in the resulting document
when reading.

---

## ✍️ Write Options

### ``INDENTATION``
|                                                                       Type                                                                        |   Default    |
|:-------------------------------------------------------------------------------------------------------------------------------------------------:|:------------:|
| [IndentationPolicy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/IndentationPolicy.html) | ``STANDARD`` |

Controls the indentation to apply when writing.

---

### ``SPACING``
|                                                                   Type                                                                    |   Default    |
|:-----------------------------------------------------------------------------------------------------------------------------------------:|:------------:|
| [SpacingPolicy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/SpacingPolicy.html) | ``STANDARD`` |

Controls the spacing to apply when writing.

---

### ``PADDING``
|                                                                   Type                                                                    |   Default    |
|:-----------------------------------------------------------------------------------------------------------------------------------------:|:------------:|
| [PaddingPolicy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/PaddingPolicy.html) | ``STANDARD`` |

Controls the padding to apply when writing.

---

### ``LINE_SEPARATOR``
|                                                                   Type                                                                    |  Default   |
|:-----------------------------------------------------------------------------------------------------------------------------------------:|:----------:|
| [LineSeparator](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/LineSeparator.html) | ``SYSTEM`` |

The line separator to use when writing and normalizing.
Both Windows and Unix style line endings can always be read,
irrespective of the value of this option.

---

### ``ARRAY_STRATEGY``
|                                                                   Type                                                                    |   Default   |
|:-----------------------------------------------------------------------------------------------------------------------------------------:|:-----------:|
| [ArrayStrategy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/ArrayStrategy.html) | ``DYNAMIC`` |

Determines how an array of non-table values should be written;
specifically when any given element should be placed on its own line.

---

### ``WRITE_BOM``
|                                                                     Type                                                                      |    Default     |
|:---------------------------------------------------------------------------------------------------------------------------------------------:|:--------------:|
| [OrderMarkPolicy](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api/latest/io/github/wasabithumb/jtoml/option/prop/OrderMarkPolicy.html) | ``IF_PRESENT`` |

Determines whether a BOM should be written.

---

### ``WRITE_EMPTY_TABLES``
|    Type     |  Default  |
|:-----------:|:---------:|
| ``boolean`` | ``false`` |

If true, table headers will be written even if the body
of the table is empty (no key-values or comments).

---

### ``WRITE_COMMENTS``
|    Type     | Default  |
|:-----------:|:--------:|
| ``boolean`` | ``true`` |

If true, comments defined on values will be written.
