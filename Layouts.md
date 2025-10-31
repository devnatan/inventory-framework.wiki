**Layouts** is a InventoryFramework feature that let you organize items in a view by “drawing” where each item should go.

## Configuration

In your view configuration, you can define which layout will be applied to the view. Before doing so, keep in mind the following:

* A **layout** is represented as a `String[]`, where each string corresponds to a row.
* The number of **rows** in the array must match the number of rows in the inventory.
* Each string in the array must have the same **length** as the number of inventory columns.

<img alt="image" src="https://github.com/user-attachments/assets/9091cd1a-8c37-4ef7-85f7-54309d7ebec5" align="right" />

```java
@Override
public void onInit(@NotNull ViewConfigBuilder config) {
    config.layout(
        "#########",
        "#       #",
        "#       #",
        "#       #",
        "#       #",
        "#########"
    );
}

@Override
public void onFirstRender(@NotNull RenderContext render) {
    render.layoutSlot('#', new ItemStack(Material.BLACK_STAINED_GLASS_PANE));
}
```

> [!TIP]
> If you define a layout but **don’t specify** a fixed inventory size, the inventory will automatically use the dimensions of the layout.

## Example Usage

After configuring the layout, it is necessary to define the item that will be rendered for each character, use the `layoutSlot` function of the rendering context for that.

In the example below an item is rendered for character 'A' of the layout.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/6eca6c25-3da8-4b89-b623-20371b855e9c" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
        "         ",
        " AAAAAAA ",
        " AAAAAAA ",
	" AAAAAAA ",
        " AAAAAAA ",
	"         "
    );
}

@Override
public void onFirstRender(RenderContext render) {
    render.layoutSlot('A', new ItemStack(Material.GOLD_INGOT));
}
```

Multiple characters can be used in the same layout. In the example below the characters "A" and "B" are rendered for different items.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/e31e35a7-9722-4ceb-b77a-894b11322e99" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
	"         ",
	" AAAAAAA ",
	" A BBB A ",
	" A BBB A ",
	" AAAAAAA ",
	"         ");
    }

@Override
public void onFirstRender(RenderContext render) {
    render.layoutSlot('A', new ItemStack(Material.DIAMOND));
    render.layoutSlot('B', new ItemStack(Material.GOLD_INGOT));
}
```

There is a function that exposes the current iteration index for each character rendered in the layout, you can use that for whatever you want to do with those indexes. 

In the example below we render an item in the letter F whose value is the current iteration index.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/4527f831-e095-43ba-a302-3b70c3051263" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
	"         ",
	"  FFFFF  ",
	"  FFFFF  ",
	"  FFFFF  ",
	"  FFFFF  ",
	"         "
    );
}

@Override
public void onFirstRender(RenderContext render) {
    render.layoutSlot('F', (index, builder) ->
	builder.withItem(new ItemStack(Material.DIAMOND, index))
    );
}
```