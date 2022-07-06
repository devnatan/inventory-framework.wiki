Before get started, make sure you have the [JitPack repository](https://jitpack.io) included in your
build configuration.

[![Jitpack](https://jitpack.io/v/DevNatan/inventory-framework.svg)](https://jitpack.io/#DevNatan/inventory-framework)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

## Bundle

The IF BOM includes all modules available on all platforms and all feature modules in the project except those that are
executable.

```groovy
dependencies {
    implementation 'com.github.DevNatan:inventory-framework:2.5.1-rc.1'
}
```

```xml

<dependency>
    <groupId>com.github.DevNatan</groupId>
    <artifactId>inventory-framework</artifactId>
    <version>2.5.1-rc.1</version>
</dependency>
```

## Shared

Contains code shared between all modules.

```groovy
dependencies {
    implementation 'com.github.DevNatan:inventory-framework-shared:2.5.1-rc.1'
}
```

```xml

<dependency>
    <groupId>com.github.DevNatan</groupId>
    <artifactId>inventory-framework-shared</artifactId>
    <version>2.5.1-rc.1</version>
</dependency>
```

## Kotlin DSL

[Kotlin](https://github.com/JetBrains/Kotlin) module provides useful extensions for working with IF views in Kotlin.
This module uses version 1.7 of the Kotlin SDK.

```kotlin
dependencies {
    implementation("com.github.DevNatan:inventory-framework-kotlin-dsl:2.5.1-rc.1")
}
```

> The Kotlin module only depends on `kotlin-stdlib` and it is not transitive, i.e. the module will not provide the Kotlin SDK and you will need to have the SDK in the classpath of your project that uses the IF.

## Bukkit/Spigot

This package provides useful APIs to be specifically used when there is a need to get Bukkit API objects in the IF high
level API, for example: when you need to cast a [`ViewSlotClickContext`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/ViewSlotClickContext.java) to a [`BukkitClickViewSlotContext`](https://github.com/DevNatan/inventory-framework/blob/main/bukkit-api/src/main/java/me/saiintbrisson/minecraft/BukkitClickViewSlotContext.java).

```groovy
dependencies {
    implementation 'com.github.DevNatan:inventory-framework-bukkit-api:2.5.1-rc.1'
}
```

```xml
<dependency>
    <groupId>com.github.DevNatan</groupId>
    <artifactId>inventory-framework-bukkit-api</artifactId>
    <version>2.5.1-rc.1</version>
</dependency>
```

### Preventing Library Conflicts

There is a good chance that the inventory-framework library will be used in different plugins within
your server, these plugins share the same classpath, if a plugin is using a different version of the
IF compared to the others there will be a **version conflict because it has been shaded** inside
that plugin.

To prevent this, we always provide the library in plugin format (.jar) to be placed in your plugins
folder and used by all your plugins.

Add the inventory framework as a dependency of your plugin to be able to access it.

```yaml
depend: [ InventoryFramework ]
```

**When you have the IF in your plugins you shouldn't compile them together with your projects, but put them as a `compileOnly` and `runtimeOnly` dependency in Gradle and scoped `provided` in Maven.**

> **You can install the latest version of the InventoryFramework Bukkit plugin on
the [Releases tab](https://github.com/DevNatan/inventory-framework/releases) on Github.**

## Sponge

Not yet supported :(