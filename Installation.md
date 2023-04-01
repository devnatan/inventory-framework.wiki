Framework artifact, represents the [`framework`](https://github.com/DevNatan/inventory-framework/tree/main/framework) module, it's not a bundle.\
You will still need the artifact for your current platform.
```groovy
dependencies {
    implementation 'me.devnatan:inventory-framework:3.0.0-beta'
}
```

### Bukkit Platform

```groovy
dependencies {
    implementation 'me.devnatan:inventory-framework-bukkit:3.0.0-beta'
}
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