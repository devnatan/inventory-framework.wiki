## Table of Contents

* [Platform Bundle](#platform-bundle)
* [Bukkit](#bukkit)
  * [Preventing Library Conflicts](#preventing-library-conflicts)
* [Integration with External Features](#integration-with-external-features)

## Platform Bundle

The Inventory Framework provides a bundle for adding everything needed for its use, except platform-specific things like Bukkit and Sponge.

```groovy
dependencies {
    implementation(platform('me.devnatan:inventory-framework:3.0.0-EAP-SNAPSHOT'))
}
```

## Bukkit

If you are using the [Platform Bundle](#platform-bundle) you can omit the dependency version.
```groovy
dependencies {
    implementation 'me.devnatan:inventory-framework-bukkit'
}
```

#### Preventing Library Conflicts

There is a good chance that the inventory-framework library will be used in different plugins within
your server, these plugins share the same classpath, if a plugin is using a different version of the
IF compared to the others there will be a __version conflict because it has been shaded__ inside
that plugin.

1. Install IF latest version for your platform on [Github Releases](https://github.com/DevNatan/inventory-framework/releases).
2. Add the inventory framework as a dependency of your plugin to be able to access it.

   ```yaml
   depend: [ InventoryFramework ]
   ```
3. Put the downloaded platform plugin in your `plugins` directory.

> **Note:** When you have the IF in your plugins you shouldn't compile them together with your projects, but put them as a `compileOnly` and `runtimeOnly` dependency in Gradle and scoped `provided` in Maven.

## Integration with External Features

First, you need to get the notation of this feature to apply it in your project, usually in the "Project Setup" section of the documentation of that feature you can get this information.

In this example we will use the [Anvil Input](Anvil-Input) feature.

1. Include the dependency on your project.
```java
dependencies {
    implementation 'me.devnatan:inventory-framework-anvil-input'
}
```

2. You can apply it so much locally that it's recommended if you need to control which frameworks can have this feature.\
```java
import static me.devnatan.inventoryframework.feature.AnvilInputFeature.AnvilInput;

viewFrame.install(AnvilInput);
```

And that's it, you now have the feature installed, go to that feature's documentation to learn how to use it.