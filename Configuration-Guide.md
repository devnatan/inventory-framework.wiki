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

* [`title(net.kyori.adventure.text.Component)`](#)
* [`size(int)`](#)
* [`maxSize()`](#)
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
