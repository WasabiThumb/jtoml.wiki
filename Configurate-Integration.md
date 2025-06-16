JToml may be used as a [Configurate](https://github.com/SpongePowered/Configurate)
format/loader through the ``jtoml-configurate`` artifact.

## Examples
```java
ConfigurationFormat format = ConfigurationFormat.forExtension("toml");
ConfigurationNode node = format.create(this.getClass().getResource("foo.toml")).load();
```
```java
TomlConfigurationLoader loader = TomlConfigurationLoader.builder()
        .path(target)
        .set(JTomlOption.LINE_SEPARATOR, LineSeparator.LF)
        .build();

loader.save(node);
```
