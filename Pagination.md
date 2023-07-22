Pagination is a component that allows you to display a large amount of data in an view by separating it into pages.

## Table of Contents
* [Project Setup](#project-setup)
* [Getting Started](#getting-started)
  * [Creating a Pagination](#creating-a-pagination)
  * [Navigation](#navigation)
  * [Working with Layouts](#working-with-layouts)
  * [Per-Player Data Source](#per-player-data-source)
  * [Mutating Data Source](#mutating-data-source)
  * [Handling Page Switch](#handling-page-switch)
  * [Multiple Paginations](#multiple-paginations)
* [Internals](#internals)
* [Replicating Legacy Behavior](#replicating-legacy-behavior)

## Project Setup

Pagination is available under the `inventory-framework-pagination` artifact.\
See the [Integration with External Features](https://github.com/DevNatan/inventory-framework/wiki/Installation#integration-with-external-features) documentation if you don't know yet how to install a feature.

```kotlin
implementation 'me.devnatan:inventory-framework-pagination:3.0.0-alpha'
```

## Getting Started

Pagination state exposes a specific type of value called [`Pagination`](https://github.com/DevNatan/inventory-framework/blob/8e8fde2c84a5305285353bb98cfd7a9f1bda2fb7/api/src/main/java/me/devnatan/inventoryframework/component/Pagination.java#L20) which **is where the pagination data of a context is stored**, it contains several functions such as the number and index of the current page, next and previous pages, pagination data, navigation, among others. 

Dive into this to discover the possibilities of what to do with pagination for a context.

```java
final State<Pagination> pagination = paginationState.get(context);
```

### Creating a Pagination

To create a pagination state you have two essential parameters:
1. `sourceProvider` will be used to define the **pagination data**, e.g.: a list of things.
2. `itemFactory` will be used to **create the items that will be displayed** in the view for each paginated element, e.g.: a head of a player.

```java
private final State<Pagination> paginationState = paginationState(sourceProvider, itemFactory);
```

In the example below, our data to be paginated is **a list of player names** that we provide in the `sourceProvider` parameter, and for **each name we will display a head** provided by the `itemFactory` parameter.

<img src="https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, $) -> item.withItem(new ItemStack(PLAYER_HEAD))
);
```

<br/>
<br/>

The second parameter, `itemFactory` is a [`BiConsumer<T, V>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) being `T` what you will use to define your item, it is the same type used to create the items in the [`slot`](Basic-Usage#adding-items), [`layoutSlot`](Layouts), etc., and `V` is the element being paginated, in our case a `String` that's the player name.

<img src="https://user-images.githubusercontent.com/24600258/226114778-b32b5c01-550c-424c-92e3-fb570f8c37db.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

private ItemStack createHead(String name) { ... }
```

***TIP:** Create a function for creating items that will be paginated to improve readability.*

### Navigation

Navigation is no secret and there are some very explicitly named functions for it.
* `back()` Backs to the previous page if available.
* `advance()` Advances to the next page if any.
* `switchTo(n)` Jumps to a specific page *index* - not page number, index.

```java
@Override
public void onFirstRender(RenderContext render) {
    Pagination pagination = paginationState.get(render);

    render.firstSlot(new ItemStack(Material.ARROW))
        .cancelOnClick()
        .displayIf(pagination::canBack)
        .onClick(pagination::back);

    render.lastSlot(new ItemStack(Material.ARROW))
        .cancelOnClick()
        .displayIf(pagination::canAdvance) 
        .onClick(pagination::advance);
}
```

### Working with layouts

IF adapts the pagination automatically if there is a defined layout. [Read about how to add a layout to your view](Layouts).

Look how this code similar to the previous examples but with more items behaves with and without layout.

<div align="center">

| No layout | With layout |
|:-:|:-:|
| <img src="https://user-images.githubusercontent.com/24600258/226115560-e4977586-b0c9-4b5c-bc00-ad25a87b7063.png" alt="Preview"> | <img src="https://user-images.githubusercontent.com/24600258/226115633-b01f910e-bdc7-4259-803a-e811152fdbaf.png" alt="Preview" align="right"> |

</div>

<p align="center"><b>Code used in "with layout" example</b></p>

```java
private final State<Pagination> paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Steve", "Github", "SpiderMan"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
        "         ",
        "  OOOOO  ",
        "         "
    );
}
```

### Per-Player Data Source

By default the paging state allows providing multiple types of data source, a static data source can be defined for paging externally provided data that does not need a context, e.g. the server's warps.

```java
final class WarpsListView extends View {

    private final State<Pagination> paginationState;

    private WarpsListView(WarpsManager warpsManager) {
        this.paginationState = paginationState(
            warpsManager.getWarps(),
            (itemBuilder, warp) -> itemBuilder.withItem(...)
        );
    }

}
```

Now when more context data is needed like for example: the userid, name, or anything else from the context, we start working with a per-player dynamic data source (it's per context but we'll use the term "per-player" to make it easier to understand).

The paging state provides an overload containing `Function<IFContext, T>` which can be used as a way to assign the paging data source using the current context as a parameter.

**In the example below we will create an inventory whose pagination source will be the player's inventory items.**
```java
private final State<Pagination> paginationState = paginationState(
    (context) -> Arrays.asList(context.getPlayer().getInventory().getContents()),
    (itemBuilder, value) -> ...
);
```

### Mutating Data Source

TBD
`pagination.updateDataSource(...)`

### Handling Page Switch

Handling of page switching is something little used so it is not accessible directly in the quick function `paginationState`, it will be necessary to use the advanced pagination builder for that `buildPaginationState`.

```java
private final State<Pagination> paginationState = buildPaginationState(...)
    .onPageSwitch((context, pagination) -> {
        // ... do something on page switch ...		
    })
    .build();
```

> 

### Multiple paginations

As stated in the [Introduction](#introduction), pagination is a component and as it is possible to have multiple components in the view you can have multiple paginations as well. You just **need to define the target layout character for each pagination**.

In the example of this topic, we will render **two paginations side by side**, the one on the **left side as "L"** and the one on the **right side as "R"**.

```java
private final State<Pagination> leftPaginationState = buildPaginationState(...)
    .layoutTarget('L')
    .itemFactory((item, value) -> item.withItem(new ItemStack(Material.GOLD_INGOT)))
    .build();

private final State<Pagination> rightPaginationState = buildPaginationState(...)
    .layoutTarget('R')
    .itemFactory((item, value) -> item.withItem(new ItemStack(Material.IRON_INGOT)))
    .build();
```

And then just create a layout that contains both "L" and "R" characters

<img src="https://user-images.githubusercontent.com/24600258/229307458-e9611ef6-31b7-482c-80d3-26d8cc7a0dda.png" alt="Preview" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
     config.size(5).layout(
	 "         ",
	 " LLL RRR ",
	 " LLL RRR ",
	 " LLL RRR ",
	 "         "
    );
}
```

Navigation is done in the same way as normal pagination, add an item to it and navigate as usual.

```java
@Override
public void onFirstRender(RenderContext render) {
    Pagination leftPagination = leftPaginationState.get(render);
    Pagination rightPagination = rightPaginationState.get(render);

    // Manipulate "L" pagination navigation
    render.slot(...).onClick(leftPagination::back)
    render.slot(...).onClick(leftPagination::advance)

    // Manipulate "R" pagination navigation
    render.slot(...).onClick(rightPagination::back)
    render.slot(...).onClick(rightPagination::advance)
}
```

## Internals

`Pagination` in addition to being a state value is also a [`ComponentComposition`](https://github.com/DevNatan/inventory-framework/blob/83409518902ec406f06a628ea90321a3385e65a5/api/src/main/java/me/devnatan/inventoryframework/component/Pagination.java) whose each child component represents a paginated element. So, it is possible to access it directly through the listing of components of the rendering context.

```java
@Override
public void onFirstRender(RenderContext render) {
    Pagination pagination = (Pagination) render.getComponents().stream()
	.filter(component -> component instanceof Pagination)
	.findFirst()
        .get();
}
```

## Replicating Legacy Behavior

In version 2 and earlier there were specific ways to create navigation for pagination like `<` and `>` in the layout and other predefined things, that doesn't exist anymore.

If you want to **replicate the behavior of previous versions** you can use `layoutSlot`. `<` will be the "previous page item" item and `>` the "next page item" one.

<details>
  <summary>Before - version 2 and earlier</summary>

```java
final class MyPaginatedView extends PaginatedView<...> {

    public MyPaginatedView() {
        super(3, "My Paginated View")
        setSource(...);
        setLayout(
	     " OOOOOOO ",
	     " OOOOOOO ",
	     "   < >    "
        );
        setPreviousPageItem((context, item) -> {
            item.withItem(new ItemStack(Material.ARROW))
                .onClick(click -> click.paginated().switchToPreviousPage());
        });
        setNextPageItem((context, item) -> {
            item.withItem(new ItemStack(Material.ARROW))
                .onClick(click -> click.paginated().switchToNextPage());
        });
    }
}
```

</details>

<details>
  <summary>After - version 3</summary>

```java
final class MyPaginatedView extends View {

    private final State<Pagination> paginationState = paginationState(...);

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(3).title("My Paginated View").layout(
	    " OOOOOOO ",
	    " OOOOOOO ",
	    "   < >    "
	);
    }

    @Override
    public void onFirstRender(RenderContext render) {
        final Pagination pagination = paginationState.get(render);
        render.layoutSlot('<').onClick(pagination::back);
        render.layoutSlot('>').onClick(pagination::advance);
    }
}
```

</details>


## Next Topics
Learn how to simplify, shorten and improve interview navigation using the [History](History-feature) feature.