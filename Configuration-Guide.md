*...This document is still being written...*

* [Container Properties](#container-properties)
* [Affects Player Interaction](#affects-player-interaction)
* [Structure Modification](#structure-modification)
* [Internal Behavior](#internal-behavior)
* [Extension to External Features](#extension-to-external-features)

## Container Properties

#### `title(String)`

Changes the initial title of the inventory.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/089b0a86-90b3-4bb8-9c8d-d042b81cc267" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Write something");
}
```

#### `title(net.kyori.adventure.text.Component)`

Changes the initial title of the inventory.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/cadac429-a218-4428-9855-9423337cabd3" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title(Component.text("Write something")
                    .color(NamedTextColor.BLUE));
}
```

#### `size(int)`

Sets the size of the inventory.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4c446a98-19cc-4806-bda9-6f3f5fc50f01" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.size(4); // rows
    config.size(45); // full size
}
```

#### `maxSize()`

Sets the size of the inventory to the maximum possible,\
based on the inventory type.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4b04d014-066b-4196-ab8c-17bfedb44ce1" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.maxSize();
}
```

* [`type(ViewType)`](#)

## Affects Player Interaction

* [`cancelOnClick()`](#)
* [`cancelOnDrag()`](#)
* [`cancelOnDrop()`](#)
* [`cancelOnPickup()`](#)
* [`interactionDelay(Duration)`](#)

## Structure Modification

* [`layout(String[])`](#)

## Internal Behavior

* [`transitiveInitialData(boolean)`](#)

## Extension to External Features

* [`scheduleUpdate(Duration)`](#)
