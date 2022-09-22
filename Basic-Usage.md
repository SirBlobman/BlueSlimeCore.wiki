![Maven metadata URL](https://img.shields.io/maven-metadata/v?label=version&metadataUrl=https%3A%2F%2Fnexus.sirblobman.xyz%2Frepository%2Fpublic%2Fcom%2Fgithub%2Fsirblobman%2Fapi%2Fcore%2Fmaven-metadata.xml&style=plastic)

# Maven Dependency

## Repository

```xml
<repositories>
    <!-- SirBlobman Public Repository -->
    <repository>
        <id>sirblobman-public</id>
        <url>https://nexus.sirblobman.xyz/repository/public/</url>
    </repository>
</repositories>
```

## Dependency

```xml
<dependencies>
    <!-- BlueSlimeCore Plugin -->
    <dependency>
        <groupId>com.github.sirblobman.api</groupId>
        <artifactId>core</artifactId>
        <version>VERSION</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

# Gradle Dependency

## Repository

Groovy:

```groovy
repositories {
    maven {
        url "https://nexus.sirblobman.xyz/repository/public/"
    }
}
```

Kotlin:

```kotlin
repositories {
    maven {
      url = uri("https://nexus.sirblobman.xyz/repository/public/")
    }
}
```

## Dependency

Groovy:

```groovy
dependencies {
    compileOnly 'com.github.sirblobman.api:core:VERSION'
}
```

Kotlin:

```kotlin
dependencies {
    compileOnly("com.github.sirblobman.api:core:VERSION")
}
```

# Bukkit Dependency

## plugin.yml
```yml
depend:
  - "BlueSlimeCore"
```