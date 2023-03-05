Before get started, make sure you have the [JitPack repository](https://jitpack.io) included in your
build configuration.

[![Jitpack](https://jitpack.io/v/DevNatan/inventory-framework.svg)](https://jitpack.io/#DevNatan/inventory-framework)

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```

##### Bundle

The IF BOM includes all modules available on all platforms and all feature modules in the project except those that are
executable.

```groovy
dependencies {
    implementation 'com.github.DevNatan:inventory-framework:2.5.4-rc.1'
}
```

```xml

<dependency>
    <groupId>com.github.DevNatan</groupId>
    <artifactId>inventory-framework</artifactId>
    <version>2.5.4-rc.1</version>
</dependency>
```

##### Bukkit Platform

```groovy
dependencies {
    implementation 'com.github.DevNatan:inventory-framework-bukkit-api:2.5.4-rc.1'
}
```

```xml
<dependency>
    <groupId>com.github.DevNatan</groupId>
    <artifactId>inventory-framework-bukkit-api</artifactId>
    <version>2.5.4.rc.1</version>
</dependency>
```

## Preventing Library Conflicts

There is a good chance that the inventory-framework library will be used in different plugins within
your server, these plugins share the same classpath, if a plugin is using a different version of the
IF compared to the others there will be a __version conflict because it has been shaded__ inside
that plugin.

1. Install IF latest version for your platform on [Github Releases](https://github.com/DevNatan/inventory-framework/releases).
2. Add the inventory framework as a dependency of your plugin to be able to access it.
   ```yaml
   depend: [ InventoryFramework ]
   ```
3. **Note:** When you have the IF in your plugins you shouldn't compile them together with your projects, but put them as a `compileOnly` and `runtimeOnly` dependency in Gradle and scoped `provided` in Maven.
4. Put the downloaded platform plugin in your `plugins` directory.