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
}
```

## Item rendering Function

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
            ViewItem item,
            Integer value
    ) {
    }

}
```

Notice that you have three parameters in the item rendering function:

* **context** is a variation of ViewContext for paginated inventories, it contains current page information, page limit
  and other player context information.
* **item** an empty mutable item entry, this will be the item that you will have to modify so that it fits according to
  what will be displayed on the page for the player;
* **value** the current value being computed by the IF for the page the player is on.

> As I said earlier, you don't have to worry about where your data is, the IF will give you everything in the item
> rendering function.

To define which item will be rendered, you will have to mute the ViewItem parameter and place the item you want.

```java
viewItem.withItem(...);
```

You can also perform regular functions just like in other slot types, on these items.

```java
viewItem.withItem(...).onClick(click -> {
   /* do something on click */
});
```

onRender and onUpdate works too, `updateSlot()` dont call `onItemRender` again, this function is called
only when a page successfully renders, for each item.
```java
// dont work, `withItem` sets a default fallback item and will not call onItemRender again!
viewItem.withItem(condition ? A : B).onClick(ViewContext::updateSlot);
```

```java
// works, will call default item render pipeline like other non-paginated items
// item will be rendered based on given "condition"
viewItem.rendered(() -> condition ? A : B).onClick(ViewContext::updateSlot)
```

## Defining the Data Source

Well, if you tested your paginated inventory code, you probably saw that an error occurred, that's why we didn't define
where the IF will get this data to be rendered from, you now have to specify your data source.

To define paginated data you must be inside a PaginatedView and use the PaginatedView's data source definition
method.

#### `setSource(List<? extends T>)`
For synchronous *static* pagination. Useful for data that'll will never change. Calling `update()` will not update the source.
```java
setSource(new ArrayList<>());
```

#### `setSource(Function<PaginatedViewContext, List<? extends T>>)`
For synchronous *dynamic* pagination. Useful for dynamic data like cached server warps list that can be loaded in a blocking
way, that is, render/update will be blocked until pagination source is available.
```java
setSource($ -> teleportManager.getWarps());
```

Also player-aware data like cached player list of homes
```java
setSource(context -> homesManager.getHomes(context.getPlayer()))
```

#### `setSourceAsync(Function<PaginatedViewContext, CompletableFuture<List<? extends T>>)`
For asynchronous *dynamic* pagination.
Accepts a CompletableFuture and is useful for data
* obtained from source that cannot/wasn't cached in memory;
* from a remote provider;
* that needs to be loaded in another thread.

The difference from this one to the previous one is that this is a future, when the data is rendered it will wait until
the future is complete to finish rendering.

```java
setSourceAsync(context -> dataRepository.getHomes(context.getPlayer()));
```

As this is an asynchronous operation, it is possible to observe the process from the call to the end of rendering and even in case of errors.
Returns an [AsyncPaginationDataState](https://github.com/DevNatan/inventory-framework/blob/main/shared/src/main/java/me/saiintbrisson/minecraft/AsyncPaginationDataState.java).
```java
setSourceAsync(...)
        .onStart(context -> /* Loading page */)
        .onSuccess((context, data) -> /* Page rendered with data.size() items */)
        .onError((context, throwable) -> /* Failed to load page */)
        .onFinish(context -> /* Page load finished */)
```



**Pagination data either static/dynamic can only be set once!**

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

## Regular View vs Context source

All contexts inherit data from their parents, and those parents inherit data from your root view (where they came from),
when you define paging data for your view, the context will use that data.

Now, if you set the paging data **specific to a context**, for example, imagine that the paging data **depends on data
from the player opening the view** to be determined, for example, if your view is a skill list of a player, you will
have to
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
        if (playerDataAvailable)
            context.paginated().setSource(playerData);
    }

}
```

If player data is available it will player data, otherwise it will render global data.

> You can omit the paging data defined in the constructor in case you are going to define it for context later in the
> render function.

## Asynchronous Pagination (v2.5.1+)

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

## Layout

Of course, you won't leave your items scattered on the menu in a disorderly way, we already expected that and for that
we created the layout to make everything beautiful in its place.

The layout is a pattern of characters that you will use to determine where each item will go on your page.

**You can define layouts in two scopes:**

* **View**: The same layout will be used in that view forever.
* **Context**: Only a specific context will use a layout pattern which for some reason
  must be different from the layout defined in the View or other layouts.

> If you define both layouts, for the View and for the context, the layout of the context will take precedence.

First, as I said before, a layout is a pattern of characters that you will use to determine where items will go,
these characters are:

* `O` will have a paginated item in the inventory;
* `X` an empty slot in the inventory;
* `<` where "previous page" will be positioned;
* `>` where "next page" will be positioned.

**There are rules for creating a layout that you should pay attention to**

* The width of the pattern must be the same number of columns as the inventory;
* The height of the pattern must be the same number of rows as the inventory;
* If you define an item in the layout and don't define it in the code an error will be thrown.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
        setLayout(
                "XXXXXXXXX",
                "XOOOOOOOX",
                "XXXXXXXXX"
        );
    }

}
```

You can also set it in the View's `onRender` rendering function as I said earlier too.

```java
@Override
protected void onRender(ViewContext render){
        setLayout(
        "XXXXXXXXX",
        "XOOOOOOOX",
        "XXXXXXXXX"
        );
        }
```

Set the layout only for a specific context using `ViewContext#setLayout`.

```java
@Override
protected void onRender(ViewContext render){
        render.setLayout(
        "XXXXXXXXX",
        "XOOOOOOOX",
        "XXXXXXXXX"
        );
        }
```

In our container, items will be positioned in the center, with spaces on the side in the second row.

> Note that the number of rows in my layout is the same as the number of rows in my inventory, and the character span of
> the layout is the number of columns I have in my inventory, 9.

### User-defined pattern (v2.5.0+)

There are cases where we want to define custom items within our layout, but generally this requires a lot of
calculations e.g. to define items at the ends of the inventory, below, above, and anywhere, starting from version 2.5,
IF has made it easier for you. life allowing proper characters to be defined in the layout.

So here we go, let's say you want to place panes of glass on the edges of your inventory, like you would have done
before:

* Would calculate inventory edges to get correct slot positions
* And then, render in these slots, a pane of glass.

You would probably spend a little time and even have a little headache for this, now you can do it with just one line.
**Let's say `P` is our custom item.**

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "P44t33rns :)");
        setLayout(
                "PPPPPPPPP",
                "POOOOOOOP",
                "PPPPPPPPP"
        );
        setLayout('P', item -> item.withItem(myPlatformItemStack));
    }

}
```

> Anything that is set to "P" in our layout will be rendered with the value of our factory set
> in `setLayout(character, factory)`.

The item factory for the layout is of type `Consumer<ViewItem>`

```java
setLayout('P', item -> viewItem.withItem(...));
```

You can define besides the display item, functions for that item so for example:
Make the inventory close when someone clicks on that item.

```java
setLayout('P', item -> viewItem.withItem(...).onClick(ViewContext::close));
```

## Navigation

The IF handles the navigation of paginated views for you automatically, the only thing you need to do is determine the
look of the item that will be rendered and what else you want to do with that item, when these items are clicked the
navigation will be performed.

Define them in the constructor of your paginated view.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");

        setPreviousPageItem(item -> item.withSlot(2).withItem(...));
        setNextPageItem(item -> item.withSlot(4).withItem(...));
    }

}
```

#### Layout Reserved Navigation Characters

The characters `<` and `>` are reserved for paginated view navigation items.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
        setLayout(
                "XXXXXXXXX",
                "XOOOOOOOX",
                "XXX<X>XXX"
        );
    }

}
```

When using layout, you will not need to determine the slot the item will be placed in, as the slots have been determined
with the characters reserved in the layout.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {

    public MyPaginatedView() {
        super(3, "It's cool :)");
        setLayout(
                "XXXXXXXXX",
                "XOOOOOOOX",
                "XXX<X>XXX"
        );

        setNavigateBackItemFactory((context, item) -> item.withItem(myPlatformItemStack));
        setNavigateNextItemFactory((context, item) -> item.withItem(myPlatformItemStack));
    }

}
```

## Do & Don't

Paginated views are a great way to define data in your inventory when you have a large amount of data.

Once you set the item rendering function and data source, you can open the player's inventory and it will be working.

**Beware of item rendering function!!**\
The paginated inventory item rendering function is called thousands of times according to your data,
so it is not designed for you to do external computations. The correct thing is that you use
context data to determine what will be rendered and to get data coming from other contexts.

For example: suppose you have a user object that you need it in the item render function:

**❌ DON'T**\
Don't compute anything inside the item render function.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {
    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem item,
            T value
    ) {
        User user = getUserFromDatabase();
    }
}
```

**✔️ DO**\
Move the necessary computation to `onOpen`.

```java
public final class MyPaginatedView extends PaginatedView<Integer> {
    private static final String USER_CONTEXT_KEY = "user";

    @Override
    protected void onOpen(OpenViewContext context) {
        context.set(USER_CONTEXT_KEY, ...);
    }

    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem item,
            T value
    ) {
        // now user is available because you defined it on `onOpen`
        User user = render.get(USER_CONTEXT_KEY);
    }
}
```

Or even open the View with the player information.

We do not recommend this method because it is ideal that the methods of the View are encapsulated in it,
and the **context will be defined regardless of the data of who opened the view** (where `open` was
called), so if you have a view which can be opened in several places in the code,
for example: clicking on an item in the inventory or executing the command, both will work homogeneously.

It can be used without any problems.

```java
// somewhere you will open the inventory
viewFrame.open(player, ImmutableMap.of(USER_CONTEXT_KEY,computedUser));
```

```java
public final class MyPaginatedView extends PaginatedView<Integer> {
    static final String USER_CONTEXT_KEY = "user";

    @Override
    protected void onItemRender(
            PaginatedViewSlotContext<Integer> render,
            ViewItem item,
            T value
    ) {
        // now user is available because you defined it before
        User user = render.get(USER_CONTEXT_KEY);
    }
}
```

## Handle Page Switch

There are cases where we want to display the current page where the player is in the inventory title,
in some inventory frameworks the code closes the player's current inventory and opens a new one whose
title contains the page the player went to.

But with the IF this wouldn't work because we don't want
the player's inventory to close, and more than that, we want their context to hold anyway.

Let's go to the examples, **consider that the title of your inventory is:**

```
My Awesome Inventory
```

But that when the player switches pages **he becomes something similar to this**

```
My Awesome Inventory (4/12)
```

You can use three IF functionalities together to achieve this result, namely:

* `onPageSwitch` is a PaginatedView function that is called when a player switches pages.
* `updateTitle` is a ViewContext function used to change the title of the inventory.
* `resetTitle` is a ViewContext function used to change the title of the inventory to its initial state (
  after `updateTitle` has been used).

```java
public final class MyPaginatedView extends PaginatedView<Integer> {
    @Override
    protected void onPageSwitch(PaginatedViewContext<Integer> pageSwitch) {
        // pages starts at 0
        final int currentPage = pageSwitch.getPage();

        // if the player is on the homepage we don't want to display (1/12) 
        // but actually the default title of the inventory so we reset it
        if (currentPage == 0) {
            pageSwitch.resetTitle();
            return;
        }
        
        // takes the current title and adds the page value to it.
        final int maxPages = pageSwitch.getPagesCount();
        pageSwitch.updateTitle(String.format(
                "%s (%d/%d)",
                pageSwitch.getView().getTitle(),
                currentPage + 1,
                maxPages
        ));
    }
}
```

When the page is changed, the title will change.

## Manual Page Switch

If you don't want to set page toggle items this way or want to change pages using another item,
the PaginatedViewContext has functions that will help you with that.

* `switchToPreviousPage()` returns to the previous page;
* `switchToNextPage()` advances to the next page;
* `switchToPage(page)` go to a specific page.