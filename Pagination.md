IF pagination allows you to display a large amount of data in an inventory by separating it into pages.

Pagination is a state value, that is, you have a paging value for each host, a host can be anything that implements StateHost like for example: a context. Learn more about [State Management](State-Management).

Now let's practice, create a state with paging value, just like with other states.
```java
final class MyAbsolutelyInsanePaginatedView extends View {

    private final State<Pagination> paginationState = pagination(...);

}
```

To create a pagnation state you have two essential parameters:
* `sourceProvider` will be used to define the pagination data, e.g.: a list of things.
* `itemFactory` will be used to **create the items that will be displayed** in the view for each paginated element, e.g.: a head of a player.

<img src="https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png" alt="Preview" align="right">


```java
final class MyAbsolutelyInsanePaginatedView extends View {
    
    private final State<Pagination> paginationState = pagination(
        /* sourceProvider */ Arrays.asList("Notch", "DevNatan", "Annie are you ok?"),
        /*  itemFactory  */ (item) -> item.withItem(new ItemStack(Material.PLAYER_HEAD))
    );
}
```

![image](https://user-images.githubusercontent.com/24600258/226113985-8bdd6cb4-4ca5-4b14-9dd4-e9009a5bd424.png)


In this example, our data to be paginated is **a list of player names** that we provide in the `sourceProvider` parameter, and for **each name we will display a head** provided by the `itemFactory` parameter.
