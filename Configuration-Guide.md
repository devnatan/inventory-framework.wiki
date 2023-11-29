*...This document is still being written...*

* [Container Properties](#container-properties)
* [Affects Player Interaction](#affects-player-interaction)
* [Structure Modification](#structure-modification)
* [Internal Behavior](#internal-behavior)
* [Extension to External Features](#extension-to-external-features)

## Container Properties

#### `title(String)`

Changes the initial title of the inventory.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4ed4b82e-de4a-431a-bbbc-9345e423db24" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Write something");
}
```

* [`title(Component)`](#)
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
