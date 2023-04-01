Pagination allows you to display a large amount of data in an view by separating it into pages.

## Table of Contents
* [Introduction](#introduction)
* [Quick Start](#quick-start)
* [Working with Layouts](#working-with-layouts)
* [Navigation](#navigation)
* [Dynamic Pagination](#dynamic-pagination)
* [Handling Page Switch](#handling-page-switch)
* [Multiple Paginations](#multiple-paginations)
* [Replicating Legacy Behavior](#replicating-legacy-behavior)

## Introduction

PaginationState exposes a specific type of value called [`Pagination`](https://github.com/DevNatan/inventory-framework/blob/8e8fde2c84a5305285353bb98cfd7a9f1bda2fb7/api/src/main/java/me/devnatan/inventoryframework/component/Pagination.java#L20), which **is where the pagination data of a context is stored**, it contains several functions such as the number and index of the current page, next and previous pages, pagination data, navigation, among others. 

Dive into this to discover the possibilities of what to do with pagination for a context.

```java
final State<Pagination> pagination = paginationState.get(context);
```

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

## Quick Start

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

## Working with layouts
IF adapts the pagination automatically if there is a defined layout.\
[Read about how to add a layout to your view](Layouts) and [how layouts interact with other components](Layouts#interactions-by-other-components).

Look how this code similar to the previous examples but with more items behaves with and without layout.

<div align="center">

| No layout | With layout |
|:-:|:-:|
| <img src="https://user-images.githubusercontent.com/24600258/226115560-e4977586-b0c9-4b5c-bc00-ad25a87b7063.png" alt="Preview"> | <img src="https://user-images.githubusercontent.com/24600258/226115633-b01f910e-bdc7-4259-803a-e811152fdbaf.png" alt="Preview" align="right"> |

</div>

<h6 align="center"><b>Code used in "with layout" example</b></h6>

```java
private final State<Pagination> paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Steve", "Github", "SpiderMan"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(
        "        ",
        "  OOOO  ",
        "        "
    );
}
```

## Navigation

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
        .onClick(pagination::back);

    render.lastSlot(new ItemStack(Material.ARROW))
        .cancelOnClick()
        .onClick(pagination::advance);
}
```

## Dynamic Pagination

In the [Composition](#Composition) topic I showed you a pagination with a list of names, a static list of player names but we know that in the real world we have several types of data besides static like dynamic. Inventory Framework allows you to use dynamic data, that is, the data is not defined statically but taken from a continuous source.

Straight to the point, to **create dynamic pagination just provide a data factory instead of the data directly**, that is:\
instead of passing a `List<...>`, provide `Supplier<List<...>>` , `Factory<List<...>>`**

###### Let's see a real world example of dynamic pagination data

This is a view that displays the list of players online on the server.\
Obviously players join and leave the server constantly so we couldn't use static data.

Pay close attention to the minimal difference between static and dynamic pagination data.

##### Static
This data will be the same data that will be used throughout the life cycle of that state, if players leave and enter the server nothing will change, as it is the data provided from a moment in time, that is, it will be the same data throughout life.
```java
private final PaginationState paginationState = paginationState(
    Bukkit.getOnlinePlayers(),
    (item, value) ->
);
```

##### Dynamic

```java
private final PaginationState paginationState = paginationState(
    () -> Bukkit.getOnlinePlayers(),
    (item, value) ->
);
```

## Handling Page Switch

Handling of page switching is something little used so it is not accessible directly in the quick function `paginationState`, it will be necessary to use the advanced pagination builder for that `buildPaginationState`.

```java
private final State<Pagination> paginationState = buildPaginationState(...)
    .onPageSwitch((context, pagination) -> {
        // ... do something on page switch ...		
    })
    .build();
```

> 

## Multiple paginations

As stated in the [Introduction](#introduction), pagination is a component and as it is possible to have multiple components in the view you can have multiple paginations as well. You just **need to define the target layout character for each pagination**.

In the example of this topic, we will render **two paginations side by side**, the one on the **left side as "L"** and the one on the **right side as "R"**.

```java
private final State<Pagination> leftPagination = 
    buildPaginationState(sourceProvider)
        .layoutTarget('L')
        .itemFactory((item, value) -> item.withItem(new ItemStack(Material.GOLD_INGOT)))
        .build();

private final State<Pagination> rightPagination = 
    buildPaginationState(sourceProvider)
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

## Replicating Legacy Behavior

In version 2 and earlier there were specific ways to create navigation for pagination like `<` and `>` in the layout and other predefined things, that doesn't exist anymore.

If you want to **replicate the behavior of previous versions** you can use `layoutSlot`. `<` will be the "previous page item" item and `>` the "next page item" one.

###### Before & After (version 2 and earlier vs. version 3)

<table>
<tbody>
<tr>
<td>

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

</td>
<td>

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

</td>
</tr>
</tbody>
</table>

## Next Topics
Learn how to simplify, shorten and improve interview navigation using the [History](History-feature) feature.