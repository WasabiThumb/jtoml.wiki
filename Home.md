Welcome to the [JToml](https://github.com/WasabiThumb/jtoml) Wiki! This is a textual resource
detailing how to use all of JToml's features.
For a more technical resource, see the [Javadocs](https://javadoc.io/doc/io.github.wasabithumb/jtoml-api).

## Getting JToml
JToml releases are published to [Maven central](https://repo.maven.apache.org/maven2/io/github/wasabithumb/jtoml/).
Find the latest version and use the appropriate syntax for your build script. **You may choose to require
``jtoml`` and any number of optional modules, or require ``jtoml-all`` which has JPMS (module) support.** Note that
``jtoml-all`` does not automatically require transient dependencies like Gson or Configurate.

### Gradle (Kotlin)
```kotlin
dependencies {
    implementation("io.github.wasabithumb:jtoml:VERSION")
}
```

### Gradle (Groovy)
```groovy
dependencies {
    implementation 'io.github.wasabithumb:jtoml:VERSION'
}
```

### Maven
```xml
<dependencies>
    <dependency>
        <groupId>io.github.wasabithumb</groupId>
        <artifactId>jtoml</artifactId>
        <version>VERSION</version>
        <scope>compile</scope>
    </dependency>
</dependencies>
```
