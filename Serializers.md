This page catalogs the available serializers
for use with the [serialization API](Serialization-API).

## Official

| Name                                            | Artifact                     | Types                                                                                                                     |
|:------------------------------------------------|:-----------------------------|:--------------------------------------------------------------------------------------------------------------------------|
| [``PlainTextTomlSerializer``](Plain-Serializer) | ``jtoml``                    | ``String``                                                                                                                |
| [``GsonTomlSerializer``](Gson-Serializer)       | ``jtoml-serializer-gson``    | [``JsonObject``](https://javadoc.io/doc/com.google.code.gson/gson/latest/com.google.gson/com/google/gson/JsonObject.html) |
| [``ReflectTomlSerializer``](Reflect-Serializer) | ``jtoml-serializer-reflect`` | ``TomlSerializable``, ``Map<String, ?>``, ``List<?>``, records, primitives                                                |

## Third-Party
| Name | Source | Types | Comment |
|:-----|:-------|:------|:--------|
|&nbsp;|        |       |         |
