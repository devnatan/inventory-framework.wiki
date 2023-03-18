IF pagination allows you to display a large amount of data in an inventory by separating it into pages.

Pagination is a state value, that is, you have a paging value for each host, a host can be anything that implements [`StateHost`](https://github.com/DevNatan/inventory-framework/blob/ecfa8107a5cd6ed2e6a9109215b18358496a965c/api/src/main/java/me/devnatan/inventoryframework/state/StateHost.java) like for example: a context. Learn more about [State Management](State-Management).

```java
final class MyAbsolutelyInsanePaginatedView extends View {

    private final State<Pagination> paginationState = pagination(...);

}
```

To create a pagination state you have two essential parameters:
1. `sourceProvider` will be used to define the pagination data, e.g.: a list of things.
2. `itemFactory` will be used to **create the items that will be displayed** in the view for each paginated element, e.g.: a head of a player.

## Source Provider & Item Factory

In the example below, our data to be paginated is **a list of player names** that we provide in the `sourceProvider` parameter, and for **each name we will display a head** provided by the `itemFactory` parameter.

<img src="https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = pagination(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, $) -> item.withItem(new ItemStack(PLAYER_HEAD))
);
```

<br/>
<br/>

The second parameter, `itemFactory` is a [`BiConsumer<T, V>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) being `T` what you will use to define your item, it is the same type used to create the items in the [`slot`](Basic-Usage#adding-items), [`layoutSlot`](Layouts), etc., and `V` is the element being paginated, in our case a `String` that's the player name.

<img src="https://user-images.githubusercontent.com/24600258/226114778-b32b5c01-550c-424c-92e3-fb570f8c37db.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = pagination(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

private ItemStack createHead(String name) { ... }
```

***TIP:** Create a function for creating items that will be paginated to improve readability.*

## Working with layouts
TBD

##### No layout specified

<img src="https://user-images.githubusercontent.com/24600258/226115428-f7d6fb64-f314-4e0d-8ccd-21315a29fad1.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = pagination(
    Arrays.asList("Notch", "DevNatan", "Steve", "Github", "SpiderMan"),
    (item, playerName) -> item.withItem(createHead(playerName))
);
```

##### With layout

<img src="https://user-images.githubusercontent.com/24600258/226115478-51ef8db3-7060-481a-9a88-fe6cae7e55f0.png" alt="Preview" align="right">

```java
final class MyAbsolutelyInsanePaginatedView extends View {

    private final State<Pagination> paginationState = pagination(
        Arrays.asList("Notch", "DevNatan", "Steve", "Github", "SpiderMan"),
        (item, playerName) -> item.withItem(createHead(playerName))
    );

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.layout(
            "         ",
            "  OOOOO  ",
            "         "
        )
    }

    private ItemStack createHead(String name) { ... }

}
```