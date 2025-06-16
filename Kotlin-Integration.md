The ``jtoml-kotlin`` artifact provides extensions for Kotlin. Notably adds ``KToml``, a
global instance of ``JToml``. Also adds many extra functions for coercing values,
performing primitive arithmetic, and working with arrays/tables.

## Example
```kotlin
val table = TomlTable.create()
table["foo.bar"] = "baz"
table["meaning.of.life"] = 40.asTomlPrimitive + 2
val str = KToml.writeToString(table)
```
