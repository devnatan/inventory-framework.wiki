Layouts are used to organize the items in a view in an orderly or specific way by "drawing" the spaces where the items will be placed on. 

## Table of Contents
* [Introduction](#introduction)
* [User-Defined Patterns (custom layout)](#user-defined-pattern)
* [Composition Rules](#composition-rules)
* [Interactions by Other Components](#interactions-by-other-components)

## Introduction
So let's get started, in `onInit()` change the configuration and set the `layout` property

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(...);
}
```

There is a reserved character `'O'` which is the character that represents an item that will be **filled by other view components** such as: pagination and the function `availableSlot(...)` from `onFirstRender`.

<img src="https://user-images.githubusercontent.com/24600258/224503337-f413ca61-231f-499d-b262-b6d5a1f683cb.png" alt="Preview" align="right">

```java
final class LayeredView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(3).layout(
	     "         ",
	     " OOOOOOO ",
	     "         "
	);
    }

    @Override
    public void onFirstRender(RenderContext render) {
         render.availableSlot(new ItemStack(Material.GOLD_INGOT));
    }
}
```

But **you are not limited to the `'O'` character** and the `availableSlot(...)` function, you can define any character you want in the layout. Use the `layoutSlot(...)` function to define items that represent a character in the layout.

<img src="https://user-images.githubusercontent.com/24600258/224503728-e8f75df1-78bd-4a9d-87b8-95d214e67a9b.png" alt="Preview" align="right">

```java
final LayeredView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(3).layout(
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