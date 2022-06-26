There are times when we have a large database that needs to be displayed in the inventory, but Minecraft limits us to
having a certain size for inventories that is not enough to accommodate this data in the form of an item display.

For that, we turn to pagination, pagination allows us to subdivide our data into multiple sectors (pages) so that they
are displayed within the limit of our inventory. IF helps you to do this easily.

## Type Declaration

To do a paginated inventory you first need to declare the type of data you have. This type will be defined as a type
parameter for the PaginatedView extension, come on.

First, extend the abstract class `PaginatedView`.

```java
public final class MyPaginatedView extends PaginatedView<T> {
}
```

The type parameter <T> will be the type of your data source, in these examples we will work with integers, but you can
use any type as long as there is a source for them.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
    }

}
```

> Only chest views support pagination.

## The Item Rendering Function

The PaginatedView class, which you extended earlier, requires you to override the paginated item rendering function,
which means: this function will be responsible for determining how such data will be rendered in the inventory.

You don't have to worry about anything, just determine what you want to appear and IF will do the rest.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
    }

    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem viewItem,
            Integer value
    ) { /* ... */ }

}
```

Notice that you have three parameters in the item rendering function:

* **context** is a variation of ViewContext for paginated inventories, it contains current page information, page limit
  and other player context information
* **item** an empty mutable item entry, this will be the item that you will have to modify so that it fits according to
  what will be displayed on the page for the player.
* **value** the current value being computed by the `IF for the page the player is on.

> As I said earlier, you don't have to worry about where your data is, the IF will give you everything in the item
> rendering function.

To define which item will be rendered, you will have to mute the ViewItem parameter and place the item you want.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
    }

    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem viewItem,
            Integer value
    ) {
        viewItem.withItem(MyPlatformItemStack);
    }

}
```

You can also perform regular functions just like in other slot types, on these items.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
    }

    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem viewItem,
            Integer value
    ) {
        viewItem.withItem(MyPlatformItemStack).onClick(click -> {
            /* do something on click */
        });
    }

}
```

## Defining the Data Source

Well, if you tested your paginated inventory code, you probably saw that an error occurred, that's why we didn't define
where the IF will get this data to be rendered from, you now have to specify your data source.

To define paginated data you must be inside a PaginatedView and use the PaginatedView's data source definition
method.

* [`setSource(List)`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/PaginatedVirtualView.java#L29)
  for synchronous *static* pagination.
* [`setSource(Function)`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/PaginatedVirtualView.java#L52)
  for synchronous *dynamic* pagination.
* [`setSourceAsync(CompletableFuture)`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/PaginatedVirtualView.java#L70)
  for asynchronous *dynamic* pagination.

When the pagination is **static** it means that you will provide the data, and that **data will be reused** with each
update
and **you will have to define it again** (calling the function again) to change it.

As for **dynamic** pagination, the data will be **obtained through the function you provide** to obtain the data of the
page the
user is accessing at that moment, **you will not have to define it again**.

```java
public final class MyPaginatedView extends PaginatedView<T> {

    public MyPaginatedView() {
        super(3, "It's cool :)");

        setSource(List < T >);
        setSource((PaginatedViewContext<T>) ->List<T>);
        setSourceAsync((PaginatedViewContext<T>) ->CompletableFuture<T>);
    }

}
```

## Asynchronous Pagination

###### v2.5.1+

Asynchronous paging is essential when there is a **large amount of data to be rendered** and the way the data is
retrieved must be executed in another context, which is essentially outside the Minecraft Server main thread.

For example, imagine that you need to create an inventory with pages where the data is obtained through an external HTTP
API, you will have to:

1. Make a request to this HTTP API;
2. Wait for API response;
3. Receive the response and set it as data in the view;

But note, **steps 1 and 2 cannot be executed synchronously** as this would cause the main thread to be interrupted for
these requests to be executed, thus, maybe, crashing the inventory.

For this, the IF gives you the option to do steps 1 and 2, in whatever thread you need, and performs step 3
automatically.

**Let's go to the examples.**
In our example, our API gives us a list of all books that have been written by players in our server lifecycle.

1. **Book** will be the type of data that will be paginated.

    ```java
    interface Book {

        String getAuthor();

        String getAuthor();

    }
    ```

2. We have the books HTTP service, that gets data from a specific page.\
   **Imagine that this API takes at least 2 seconds for us to respond with the books on that page.**

    ```java
    interface BooksService {

        CompletableFuture<Book> getBooks(int page);

    }
    ```

3. Create our paginated view

    ```java
    public final class BooksListView extends PaginatedView<Book> {

        public BooksListView(BooksService booksService) {
            super(6, "All books");
        }

    }
    ```

4. Set our pagination data source asynchronously\
   **The data will always be retrieved for the current page!**

    ```java
    public final class BooksListView extends PaginatedView<Book> {

        public BooksListView(BooksService booksService) {
            super(6, "All books");

            setSourceAsync(context -> booksService.getBook(context.getPage()));
        }

    }
    ```

5. Let's add some hooks to know when there was or error, when our data was rendered to make the inventory more
   interactive for the user.\
   [`setSourceAsync`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/PaginatedVirtualView.java#L70)
   returns [`AsyncPaginationDataState`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java)
   where we will define our handlers.

    * [`onStart`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java#L37)
      called when the data load cycle starts *(always called)*.
    * [`onSuccess`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java#L49)
      called when data is successfully loaded.
    * [`onError`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java#L61)
      called when data fails to load.
    * [`onFinish`](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java#L71)
      called when the data load cycle ends *(always called)*.
   ```java
    public final class BooksListView extends PaginatedView<Book> {

        public BooksListView(BooksService booksService) {
            super(6, "All books");

            setSourceAsync(context -> booksService.getBook(context.getPage()))
                .onStart(this::onPaginationStart)
                .onSuccess(context -> /* do something */)
                .onError((context, error) -> /* do something */)
                .onFinish(context -> /* do something */)
        }
   
        private onPaginationStart(PaginatedViewContext<Book> context) {
            /* do something */
        }

    }
    ```

6. And then, finally, how the book will be rendered

    ```java
    public final class BooksListView extends PaginatedView<Book> {

        public BooksListView(BooksService booksService) {
            super(6, "All books");
        }

        @Override
        protected void onItemRender(
                PaginatedViewSlotContext<Book> render,
                ViewItem viewItem,
                Book book
        ) {
            String bookName = book.getName();
            String bookAuthoir = book.getAuthor();

            viewItem.withItem(MyBookItemStack).onClick(click -> {
                /* do something on click on book */
            });
        }

    }
    ```

Now you have a functional asynchronous paginated view, you can open it to the player and it will work as you imagine it
should.

Combine this with the layouts for pagination and make your view even more beautiful and organized.

## Static vs Dynamic source

Static data is used when you know that the data that will be paginated will never change. For example, data from a
configuration file that will be loaded during server startup and will never change.

```java
public final class NodesView extends PaginatedView<Node> {

    public NodesView(List<Node> configurationNodes) {
        super(3, "It's cool :)");

        setSource(configurationNodes);
    }

}
```

Dynamic data is used when your paging data may change at some point in the server's lifecycle, for example the server's
list of teleport locations.

This is because the fabrication function will be reused whenever possible, thus making the pagination dynamic.

```java
public final class WarpsView extends PaginatedView<Warp> {

    public WarpsView(WarpsManager warpsManager) {
        super(3, "It's cool :)");

        setSource((context) -> warpsManager.getWarps());
    }

}
```

## View vs Context source

All contexts inherit data from their parents, and those parents inherit data from your root view (where they came from),
when you define paging data for your view, the context will use that data.

Now, if you set the paging data **specific to a context**, for example, imagine that the paging data **depends on data
from the player opening the view** to be determined, for example, if your view is a skill list of a player, you will have to
set the paging data only for that context as it is that player's data.

Context pagination data **must be in the view's render function**.
Works exactly like the render function defined in the constructor

```java
public final class MyPaginatedView extends PaginatedView<T> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
    }

    @Override
    protected void onRender(ViewContext context) {
        context.paginated().setSource(...);
    }

}
```

This also allows you to make a **data fallback system**, when there is no player data available, use the global data.

The rendered data will be the global ones if the condition is not satisfied, to define the data for that context.
```java
public final class MyPaginatedView extends PaginatedView<T> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
        
        setSource(globalData);
    }

    @Override
    protected void onRender(ViewContext context) {
        if (someCondition)
            context.paginated().setSource(playerData);
    }

}
```

> You can omit the paging data defined in the constructor in case you are going to define it for context later in the
> render function.