IF pagination allows you to display a large amount of data in an inventory by separating it into pages.

Pagination is a state value, that is, you have a paging value for each host, a host can be anything that implements StateHost like for example: a context. Learn more about [State Management](State-Management).

Now let's practice, create a state with paging value, just like with other states.
```java
final class MyAbsolutelyInsanePaginatedView extends View {

    private final State<Pagination> paginationState = pagination(...);

}
```

To create a pagnation state you have two essential parameters:
1. `sourceProvider` will be used to define the pagination data, e.g.: a list of things.
2. `itemFactory` will be used to **create the items that will be displayed** in the view for each paginated element, e.g.: a head of a player.

---

In the example below, our data to be paginated is **a list of player names** that we provide in the `sourceProvider` parameter, and for **each name we will display a head** provided by the `itemFactory` parameter.

<img src="https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png" alt="Preview" align="right">

```java
private final State<Pagination> paginationState = pagination(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, playerName) -> item.withItem(new ItemStack(Material.PLAYER_HEAD))
);
```

#### Now, let's display their heads
The second parameter, `itemFactory` is a [`BiConsumer<T, V>`](https://docs.oracle.com/javase/8/docs/api/java/util/function/BiConsumer.html) being `T` what you will use to define your item, it is the same type used to create the items in the [`slot`](Basic-Usage#adding-items), [`layoutSlot`](Layouts), etc., and `V` is the element being paginated, in our case a `String` that's the player name.

<img src="https://user-images.githubusercontent.com/24600258/226114648-de038537-a31c-43f4-8bd8-347871a58ad3.png" alt="Preview" align="right" width="27.6%">

```java
private final State<Pagination> paginationState = pagination(
    Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
    (item, playerName) -> item.withItem(createHead(playerName))
);

private ItemStack createHead(String name) {
    ...
}
```

***TIP:** Create a function for creating items that will be paginated to improve readability.*