IF pagination allows you to display a large amount of data in an inventory by separating it into pages.

Pagination is a state value, that is, you have a paging value for each host, a host can be anything that implements [`StateHost`](https://github.com/DevNatan/inventory-framework/blob/ecfa8107a5cd6ed2e6a9109215b18358496a965c/api/src/main/java/me/devnatan/inventoryframework/state/StateHost.java) like for example: a context. Learn more about [State Management](State-Management).

```java
final class MyAbsolutelyInsanePaginatedView extends View {

    private final PaginationState paginationState = paginationState(sourceProvider, itemFactory);

}
```

To create a pagination state you have two essential parameters:
1. `sourceProvider` will be used to define the **pagination data**, e.g.: a list of things.
2. `itemFactory` will be used to **create the items that will be displayed** in the view for each paginated element, e.g.: a head of a player.

## Composition

In the example below, our data to be paginated is **a list of player names** that we provide in the `sourceProvider` parameter, and for **each name we will display a head** provided by the `itemFactory` parameter.

<img src="https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png" alt="Preview" align="right">

```java
private final PaginationState paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, $) -> item.withItem(new ItemStack(PLAYER_HEAD))
);
```

<br/>
<br/>

The second parameter, `itemFactory` is a [`BiConsumer<T, V>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) being `T` what you will use to define your item, it is the same type used to create the items in the [`slot`](Basic-Usage#adding-items), [`layoutSlot`](Layouts), etc., and `V` is the element being paginated, in our case a `String` that's the player name.

<img src="https://user-images.githubusercontent.com/24600258/226114778-b32b5c01-550c-424c-92e3-fb570f8c37db.png" alt="Preview" align="right">

```java
private final PaginationState paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

private ItemStack createHead(String name) { ... }
```

***TIP:** Create a function for creating items that will be paginated to improve readability.*

## Working with layouts
IF adapts the pagination automatically if there is a defined layout.\
[Read about how layouts interact with other components](Layouts#interactions-by-other-components).

Look how this code similar to the previous examples but with more items behaves with and without layout.

```java
private final PaginationState paginationState = paginationState(
    Arrays.asList("Notch", "DevNatan", "Steve", "Github", "SpiderMan"),
    (item, playerName) -> item.withItem(createHead(playerName))
);
```

<div align="center">

| No layout | With layout |
|:-:|:-:|
| <img src="https://user-images.githubusercontent.com/24600258/226115560-e4977586-b0c9-4b5c-bc00-ad25a87b7063.png" alt="Preview"> | <img src="https://user-images.githubusercontent.com/24600258/226115633-b01f910e-bdc7-4259-803a-e811152fdbaf.png" alt="Preview" align="right"> |

</div>

## Dive into `Pagination`

Like other states, PaginationState exposes a specific type of value called [`Pagination`](https://github.com/DevNatan/inventory-framework/blob/8e8fde2c84a5305285353bb98cfd7a9f1bda2fb7/api/src/main/java/me/devnatan/inventoryframework/component/Pagination.java#L20), which is where the paging data of a context is stored.

```java
final Pagination pagination = paginationState.get(context);
```

It contains several functions such as the number and index of the current page, next and previous pages, pagination data, navigation, among others. Dive into this class to discover the possibilities of what to do with pagination for a context.

## Navigation

Browsing is no secret and there are some very explicitly named functions for it.
* `back()` Return to previous page if available.
* `advance()` Advances to the next page if any.
* `switchTo(n)` Jumps to a specific page index.

###### Replicating version 2 behavior

In version 2 and earlier there were specific functions to create navigation for pagination like `<` and `>` in the layout and other predefined things, that doesn't exist anymore.

If you want to replicate the behavior of previous versions you can use `layoutSlot`.\
`<` will be the "navigate backwards" item and `>` the "navigate forward" one
```java
final class OctopusView extends View {

    private final PaginationState paginationState = paginationState(...);

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(3).layout(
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

## Dynamic Source Provider

In the [Composition](#Composition) topic I showed you a pagination with a list of names, a static list of player names but we know that in the real world we have several types of data besides static like dynamic.

The Inventory Framework allows you to use dynamic data, that is, the data is not defined statically but taken from a continuous source.

###### See this example: static and dynamic random numbers

* Static – just number a list of numbers

    ```java
    paginationState(Arrays.asList(ThreadLocalRandom.current().nextInt()), ...);
    ```

* Dynamic – a *factory* of a list of numbers

    ```java
    paginationState(() -> ThreadLocalRandom.current().nextInt(), ...);
    ```

The `sourceProvider` parameter signature for static and dynamic data is different, for **static data you pass a data source directly** as a list of numbers `List<Integer>`, whereas in **dynamic you pass a factory** for a list of numbers `Supplier<List<Integer>>`.

<table>
<thead>
<th>Static</th>
<th>Dynamic</th>
</thead>
<tbody>
<tr>
<td>

* Static – source provider is a `List` of things

    ```java
    public PaginationState paginationState(List<?> sourceProvider, ...)
    ```

* Dynamic – source provider is a `Supplier`, `Function`, etc... a factory of a `List` of things

    ```java
    public PaginationState paginationState(Supplier<List<?>> sourceProvider, ...)
    public PaginationState paginationState(Function<IFContext, List<?>> sourceProvider, ...)
    ```

## Handling Page Switch
TBD

## Next Topics
Learn how to simplify, shorten and improve interview navigation using the [History](History-feature) feature.