This guide covers all configuration options available.
Use these options inside `onInit(...)` to define how a view behaves, looks, and interacts with players.

> [!TIP]
> ## Per-Player Configuration
> Before continuing, it's important to understand that the configuration defined in `onInit` serves as the **base configuration** for the view.  
> If you need to adjust the configuration *per player*—for example, changing the title only for a specific player—you can use `modifyConfig` inside `onOpen`.
> All configuration options available in `onInit` are also supported on a per-player basis within `onOpen`.
> ```java
> @Override
> public void onOpen(OpenContext open) {
>     open.modifyConfig().title("Hi, " + open.getPlayer().getName());
> }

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
