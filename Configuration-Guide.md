This guide covers all configuration options available.
Use these options inside `onInit(...)` to define how a view behaves, looks, and interacts with players.

## Per-Player Configuration

If you need to adjust the configuration *per player*—for example, changing the title only for a specific player—you can use `modifyConfig` inside `onOpen`.
All configuration options available in `onInit` are also supported on a per-player basis within `onOpen`.

<img align="right" src="https://github.com/user-attachments/assets/1c95d5f7-1afe-4540-84dd-f408d3f239c9" />

```java
@Override
public void onOpen(OpenContext open) {
    open.modifyConfig().title(String.format(
        "Hi, %s", open.getPlayer().getName()
    ));
}
```

## Inventory Appearance & Structure

Options that define how the inventory container *itself* is created.

#### `title(String)`

Sets the initial title of the inventory.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/089b0a86-90b3-4bb8-9c8d-d042b81cc267" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Write something");
}
```

#### `title(net.kyori.adventure.text.Component)`

Sets the initial title using an [Adventure Text Component](https://docs.papermc.io/adventure/text).

> [!NOTE]
> To use Adventure components as titles, make sure the `inventory-framework-platform-paper` module is on your classpath. See the [Installation guide](https://github.com/devnatan/inventory-framework/wiki/installation#paper) for details.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/cadac429-a218-4428-9855-9423337cabd3" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title(Component.text("Write something")
                    .color(NamedTextColor.BLUE));
}
```

#### `size(int)`

Sets the inventory size.

You may specify:
* Number of rows → `size(4)`
* Absolute number of slots → `size(45)`

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4c446a98-19cc-4806-bda9-6f3f5fc50f01" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.size(4);   // 4 rows (36 slots)
    config.size(45);  // explicit number of slots
}
```

<br>

#### `maxSize()`

Automatically sets the inventory to the largest size allowed by its type.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4b04d014-066b-4196-ab8c-17bfedb44ce1" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.maxSize();
}
```

<br><br><br>

#### `type(me.devnatan.inventoryframework.ViewType)`

Defines the underlying container type (e.g. `ANVIL`, `HOPPER`, `DISPENSER`…).

<img src="https://github.com/user-attachments/assets/bf1f337f-250c-499f-8091-d37a82c4c050" alt="Preview" align="right" />

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.type(ViewType.SHULKER_BOX);
}
```

## Player Interaction Rules

Controls **how players are allowed to interact** with the inventory.

#### `cancelAllInteractions()`

Shortcut to cancel all interactions.

#### `cancelOnClick()`

Cancels all click interactions. Prevents items from being moved.

<img src="https://github.com/user-attachments/assets/2832f1e0-6d98-4c29-977a-e92436027165" alt="Preview" align="right" />

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.cancelOnClick();
}
```

<br>

#### `cancelOnDrag()`

Cancels dragging items across slots.

<img src="https://github.com/user-attachments/assets/06cddc7a-42d8-47b1-8150-173b9ecd0da3" alt="Preview" align="right" />

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.cancelOnDrag();
}
```

#### `cancelOnDrop()`

Cancels item drops while the inventory is open. To cancel pickups see [`cancelOnPickup`](#cancelOnPickup).

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.cancelOnDrop();
}
```

#### `cancelOnPickup()`

Cancels item pickup while the inventory is open. To cancel drops see [`cancelOnDrop`](#cancelOnDrop).

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.cancelOnPickup();
}
```

#### `interactionDelay(Duration)` _(experimental)_

Adds a delay before any interaction becomes valid.
Actions performed before the delay ends are cancelled.

<img alt="Preview" src="https://github.com/user-attachments/assets/96a23eae-00b6-405a-8b27-38dca1e0f41f" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.interactionDelay(Duration.ofSeconds(3));
}
```
<br>

<h6 align="right">In the example video, the player clicks multiple times, but all interactions are delayed by 3 seconds.</h6>

## Structure Modification

* [`layout(String[])`](#)

## Internal Behavior

* [`transitiveInitialData(boolean)`](#)

## Extension to External Features

* [`scheduleUpdate(Duration)`](#)
