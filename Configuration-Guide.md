## Container Modification

#### `title(String)`

Changes the initial title of the inventory.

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

## Interaction

* [`cancelOnClick()`](#)
* [`cancelOnDrag()`](#)
* [`cancelOnDrop()`](#)
* [`cancelOnPickup()`](#)
* [`interactionDelay(Duration)`](#)

## Feature Specific

* [`layout(String[])`](#)
* [`transitiveInitialData(boolean)`](#)
* [`scheduleUpdate(Duration)`](#)
