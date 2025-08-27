# For Developers

Welcome to the developer documentation for the Momentum API. This guide will walk you through setting up your development environment and using the API to extend Momentum's functionality.

## Setting Up Your Environment

To develop an addon for Momentum, you need to add it as a dependency to your project.

### Maven

Add the following to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.thepixel3261</groupId>
        <artifactId>Momentum</artifactId>
        <version>API-VERSION</version> <!-- Replace with the desired API version -->
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Gradle (Kotlin DSL)

Add the following to your `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}

dependencies {
    compileOnly("com.github.thepixel3261:Momentum:API-VERSION") // Replace with the desired API version
}
```

### plugin.yml

Don't forget to add Momentum as a dependency in your `plugin.yml` file to ensure your plugin loads after Momentum:

```yaml
name: YourAddon
version: 1.0.0
main: com.yourplugin.YourAddon
depend: [Momentum]
```

## Accessing the API

The Momentum API is accessible through the `MomentumAPI` class. It's recommended to get the API instance once and store it.

```kotlin
import de.thepixel3261.momentum.api.MomentumAPI

val momentumApi = MomentumAPI.get() ?: throw IllegalStateException("Momentum plugin not found!")
```

## What's Next?

Now that you have your environment set up, you can start creating custom functionality.

*   **[Creating Custom Reward Actions](./Creating-Custom-Reward-Actions)**: Learn how to create your own reward types that can be used in `rewards.yml`.
