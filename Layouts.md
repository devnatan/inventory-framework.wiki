Layouts are used to organize the items in a view in an orderly or specific way by "drawing" the spaces where the items will be placed on. 

## Table of Contents
* [Configuration](#configuration)
* [Example Usage](#example-usage)
* [Composition Rules](#composition-rules)
* [Interactions by Other Components](#interactions-by-other-components)

## Configuration

Define in your view configuration the layout that will be used on your view. There are a few points you need to know first:
* Layout is a `String` array and the size of this array **must be the same number of rows as the inventory**.
* Each `String` in the layout **must have the same length as the inventory columns count**.
* If you specify a layout but doesn't specify a fixed container size, the size of the created container will be the size of the layout.

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(your layout here);
}
```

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

## Available Slot Interaction

There is a reserved character `'O'` which is the character that represents an item that will be **filled by other view components** such as: pagination and the function `availableSlot(...)` from `onFirstRender`.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/6eca6c25-3da8-4b89-b623-20371b855e9c" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
        "         ",
        " OOOOOOO ",
        " OOOOOOO ",
	" OOOOOOO ",
        " OOOOOOO ",
	"         "
    );
}

@Override
public void onFirstRender(RenderContext render) {
    render.layoutSlot('O', new ItemStack(Material.GOLD_INGOT));
}
```

But **you are not limited to the `'O'` character** and the `availableSlot(...)` function, you can define any character you want in the layout. Use the `layoutSlot(...)` function to define items that represent a character in the layout.

<img src="https://user-images.githubusercontent.com/24600258/224503728-e8f75df1-78bd-4a9d-87b8-95d214e67a9b.png" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
        "  FFFFF  ",
        " OOOOOOO ",
        "  FFFFF  "
    );
}

@Override
public void onFirstRender(RenderContext render) {
    render.availableSlot(new ItemStack(Material.GOLD_INGOT));
    render.layoutSlot('F', new ItemStack(Material.DIAMOND));
}
```

## Composition Rules
* Layout is a `String` array, if configured, the size of this array **must be the same number of rows as the inventory**.
* If configured, each `String` in the array **must have the same length as the inventory columns count**.
* If you specify a layout but doesn't specify a fixed container size, the size of the created container will be the size of the configured layout.

## User-Defined Patterns

TBD

## Interactions by Other Components
Layouts **take precedence over other components** and are also used to determine the position of other components on the screen e.g. pagination. If there is **a view with pagination & layout**, pagination **will use the layout to define the position of the current page items**.

Normally, the `O` character will be the reserved character that will be used by other components.