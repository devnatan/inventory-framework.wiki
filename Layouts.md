Layouts are used to organize the items in a view in an orderly or specific way by "drawing" the spaces where the items will be placed on. 

## Table of Contents
* [Installation](#installation)
* [Configuration](#configuration)
* [Example Usage](#example-usage)

## Installation

Layouts is available under the `inventory-framework-layouts` artifact.\
See the [Integration with External Features](https://github.com/DevNatan/inventory-framework/wiki/Installation#integration-with-external-features) documentation if you don't know yet how to install a feature.

```kotlin
implementation 'me.devnatan:inventory-framework-layouts:3.0.0-alpha'
```

Install on your ViewFrame
```kotlin
import me.devnatan.inventoryframework.feature.LayoutsFeature.Layouts;

ViewFrame#install(Layouts)
```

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