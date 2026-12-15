# TrustPin Maven repository

This repository holds the Maven artifacts of the TrustPin Kotlin SDK from
9.0.0. GitHub Pages serves it at <https://maven.trustpin.cloud>.

Releases up to 8.0.0 are on Maven Central.

## Use

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://maven.trustpin.cloud") {
            content { includeGroup("cloud.trustpin") }
        }
    }
}
```

Maven (`pom.xml`):

```xml
<repositories>
    <repository>
        <id>trustpin</id>
        <url>https://maven.trustpin.cloud</url>
    </repository>
</repositories>
```

Documentation: <https://docs.trustpin.cloud/sdk/kotlin>

## Contents

The release workflow of the TrustPin Kotlin SDK adds each version to
`cloud/trustpin/<artifact>/<version>/` and updates `maven-metadata.xml`.
Every artifact has a GPG signature (`.asc`) and checksums. A published
version is never changed. Do not edit the files by hand.
