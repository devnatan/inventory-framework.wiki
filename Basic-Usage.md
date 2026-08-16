On this page you will learn only the basic functionality of a Inventory Framework view.

Let's get started! Extend the `View` class.

<img alt="Preview" align="right"  src="https://github.com/user-attachments/assets/177aef7b-d2cc-41ce-ba3e-d24cce3d80a2" />

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    /* ...everything goes here... */
}
```

Customization is done through `onInit(ViewConfigBuilder)` which gets called once and before your view gets initialized.\
Override that function and use this to change things link title, size, type and so on.

**Change the title to "Octopus" with [`title(...)`](https://github.com/devnatan/inventory-framework/wiki/configuration-guide#titlestring-label)**

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/de89eb0a-5bbd-4df5-8331-2ee555c443b2" />

```java
import me.devnatan.inventoryframework.ViewConfigBuilder;

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Octopus");
}
```

<br/>

**Specify an inventory size using [`size(...)`](https://github.com/devnatan/inventory-framework/wiki/configuration-guide#sizeint-slots--sizeint-lines) or [`maxSize()`](https://github.com/devnatan/inventory-framework/wiki/configuration-guide#maxsize)**

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/eb5a8ac6-4c04-4a11-b5a6-3b3f6a5da0bc" />

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.size(5); // rows
    config.size(45); // full size
}
```

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.maxSize();
}
```

<br/>

**In the example above we change our inventory type to Item Hopper**

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/5a1ba563-c747-4ec3-8885-2405b1119c20" />

```java
import me.devnatan.inventoryframework.ViewType;

@Override
public void onInit(ViewConfigBuilder config) {
    config.type(ViewType.HOPPER);
}
```

> [!WARNING]
> Some modifiers like [`size`](configuration-guide#sizeint-slots--sizeint-lines) are only supported in specific inventory types. This is a Minecraft limitation.
>
> Non supported operations are NO-OP.

<br/>

## Per-Player Configuration

As explained before, [`onInit(ViewConfigBuilder)`](#) is called once and no Player or Entity parameter is accessible. To customize your view based on the player that is opening the inventory, use [`onOpen(OpenContext)`](#).

This handler is called before the inventory gets created and shown to the player. With it you can:
* Customize the inventory completely, just like you do on [`onInit(ViewConfigBuilder)`](#).
* Access data from previously opened inventory which you'll learn in [Navigating Between Views](navigating-between-views) topic.
* Prevent the inventory from being open.

**In the example below we change the title of the inventory to the name of the player that's opening it**

Use `modifyConfig()` to change configuration. Any option you learned earlier can be used.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/8a31fe2d-ab8d-4cab-8abe-01bf5e9420fa" />

```java
import me.devnatan.inventoryframework.context.OpenContext;

@Override
public void onOpen(OpenContext open) {
    final Player player = open.getPlayer();
    open.modifyConfig()
            .title("Hi, " + player.getName() + "!");
}
```

**Cancel the context to prevent inventory from being opened**

```java
@Override
public void onOpen(OpenContext open) {
    final Player player = open.getPlayer();
    final boolean shouldCancel = player.getName().equals("DevNatan");
    
    open.setCancelled(shouldCancel);
}
```

## Rendering Items

Inventory Framework uses the [`onFirstRender(RenderContext)`](#) to render items.

This handler is called once while inventory is being shown to the player. With it you can:
* Add items to the inventory
* Access the inventory directly (not recommended)
* Do something when the inventory is successfully shown to the player

```java
import me.devnatan.inventoryframework.context.RenderContext;

@Override
public void onFirstRender(RenderContext render) {
    /* ... */
}
```

**The most basic usage is the `slot` function**

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/f03e1244-8363-4150-b008-b68c0b94b4de" />

```java
import me.devnatan.inventoryframework.context.RenderContext;

@Override
public void onFirstRender(RenderContext render) {
    render.slot(4, new ItemStack(Material.EGG));
}
```

<br/><br/>

It is also possible to define the position of the item based on row and column.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/4a8e5898-7797-4f24-845f-64055960995d" />

```java
@Override
public void onFirstRender(RenderContext render) {
    render.slot(2, 5, new ItemStack(Material.EGG));
}
```

<br/><br/>

In case you need to add an item to the first or last slot of the inventory, using the `firstSlot` and `lastSlot`.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/68b16ba7-7c1a-4c68-8226-7abb8a38e9a2" />

```java
@Override
public void onFirstRender(RenderContext render) {
    render.firstSlot(new ItemStack(Material.EGG));
    render.lastSlot(new ItemStack(Material.EGG));
}
```

<br/><br/>

Using these functions is **highly recommended** as this function is **based on the container's settings** and is **self-adaptive**, i.e. if you change the type or size of the container or have a conditionally defined size this function **will always set the item in the right place**.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/d81b5e4b-c66b-483e-b5aa-5202bbeb9f95" />

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.type(ViewType.HOPPER);
}

@Override
public void onFirstRender(RenderContext render) {
    render.firstSlot(new ItemStack(Material.EGG));
    render.lastSlot(new ItemStack(Material.EGG));
}
```

Through the `availableSlot` function you can resemble the behavior of the `Inventory.addItem` of Bukkit that sets the item in the next available slot of the inventory.

But, this function does more than just that, it adapts to your view conditions, for example: if you have a layout it sets the item in the next available slot in the layout, now, if you have pagination it sets the item in the next available slot respecting paging limits.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/b1500728-3757-424b-9b0a-20ff2a7fc944" />

```java
@Override
public void onFirstRender(RenderContext render) {
    render.firstSlot(new ItemStack(Material.EGG));
    render.availableSlot(new ItemStack(Material.DIAMOND));
}
```

<br/>

It is especially useful in cases where there is a series of data to be iterated and defined items from this data.

<img alt="Preview" align="right" src="https://github.com/user-attachments/assets/b8673fcd-dcc5-4e17-b974-f0a6ccb92170" />

```java
@Override
public void onFirstRender(RenderContext render) {
    // not be ignored in the iteration below
    render.slot(1, new ItemStack(Material.EGG));

    for (int i = 1; i <= 5; i++) {
        render.availableSlot(new ItemStack(Material.DIAMOND, i));
}
```

### Filling a row or column

`row`/`column` let you fill a **specific** row or column, in order.

> **Each call fills exactly one item**, into the next available slot of that row/column — it does not fill the whole row/column by itself. To fill an entire row/column, call it once per item (e.g. in a loop), the same way you would with `availableSlot`.

Slots are 1-indexed and filled left-to-right for rows, top-to-bottom for columns, skipping any slot that's already occupied (e.g. by a layout item). Calling it more times than the row/column can hold throws a `SlotFillExceededException`.

```java
@Override
public void onFirstRender(RenderContext render) {
    // Each iteration fills ONE slot; 9 calls are needed to fill a 9-wide row.
    for (int i = 0; i < render.getContainer().getColumnsCount(); i++) {
        render.row(1).withItem(new ItemStack(Material.LIME_STAINED_GLASS_PANE));
    }
}
```

Use `firstRow()`/`lastRow()`/`firstColumn()`/`lastColumn()` as shortcuts for the first/last row or column, so you don't need to know the container's dimensions or hardcode `1`. These also fill one item per call.

```java
@Override
public void onFirstRender(RenderContext render) {
    render.firstRow().withItem(new ItemStack(Material.LIME_STAINED_GLASS_PANE));
    render.lastColumn().withItem(new ItemStack(Material.ORANGE_STAINED_GLASS_PANE));
}
```

#### `row(n)` vs `row(n, factory)`

Both overloads (and their `column`/`firstRow`/`lastRow`/`firstColumn`/`lastColumn` counterparts) still fill **one item per call** — the factory variant doesn't fill more slots, it just changes *when* the item builder is created:

* `row(1)` creates the builder immediately and returns it, so you configure it inline with whatever's already in scope: `render.row(1).withItem(...).onClick(...)`.
* `row(1, (index, builder) -> ...)` defers creating the builder until the slot is actually resolved, and passes you `index` — the position of that call within the row/column (0, 1, 2...) — as a parameter, instead of you tracking a loop variable yourself. This is mainly handy for pulling from a list by index or reusing a method reference across calls: `render.row(1, this::renderRowItem)`.

```java
render.row(1, (index, builder) -> builder.withItem(items.get(index)));
render.lastColumn((index, builder) -> builder.withItem(...));
```

## Rendering Dynamic Items

The declaration for rendering dynamic items is similar to static the only difference is that you will need to pass a render function parameter to the item instead of the item itself.

You will need dynamically rendered items when:
* Want them to change with every update;
* Are working with [tate Management](Advanced-State-Management).

```java
@Override
public void onFirstRender(RenderContext render) {
    render.slot(1, new ItemStack(Material.EGG));
}
```

## Initial Context Data

Data is defined initially through the opening function to be later retrieved within the view using `initialState` of the [Advanced State Management](Advanced-State-Management) feature.

**In the example below we have an initial text that will be the title of the inventory as soon as the player opens it.**

```java
class MyView extends View {
    private final State<String> textState = initialState("text");

    @Override
    public void onOpen(OpenContext open) {
        open.modifyConfig().title(textState.get(open));
    }
}
```

Now open the inventory using the state key in the initial opening data map.
```java
viewFrame.open(MyView.class, player, ImmutableMap.of("text", "Hello World"));
```

**You can use the type directly without specifying a key.**

```java
class MyView extends View {
    private final State<String> textState = initialState();

    @Override
    public void onOpen(OpenContext open) {
        open.modifyConfig().title(textState.get(open));
    }
}
```
```java
viewFrame.open(MyView.class, player, "Hello World");
```

## Registering our Views

In order for the IF to recognize your view and for you to display it to a player, you need to register it, and for that you will need what we call a ViewFrame.

On plugin `onEnable`, create a new ViewFrame instance.
```java
final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        ViewFrame viewFrame = ViewFrame.create(this);
    }

}
```

Now that you have a ViewFrame instance, you need to add your views to the ViewFrame instance, use `with(...)` to do it.
```java
final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        ViewFrame viewFrame = ViewFrame.create(this)
            .with(new MyView());
    }

}
```

You still don't have your views registered, `ViewFrame.open` will not work, now you need to call the `register` function to complete the operation.
```java
final class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        ViewFrame viewFrame = ViewFrame.create(this)
            .with(new MyView()) // add view to ViewFrame instance
            .register(); // registers this ViewFrame instance
    }

}
```

> **As soon as you register a ViewFrame it is available in Bukkit's ServicesManager in case you need to access it from elsewhere.**

Also, there is a function called `unregister` in ViewFrame for dynamic unregistering, it is not necessary that you call it in `onDisable` the IF already does it automatically.

## Opening and Closing

Now you can open your view for a player, for that, access your recently created ViewFrame instance from the [Registering our Views](#registering-your-views) section and call `open`.
```java
viewFrame.open(MyView.class, player);
```

The example below opens `MyView` for the player every time he writes something in the chat.
```java
final class MyPlugin extends JavaPlugin implements Listener {

    // Move to a final value to use it later
    private final ViewFrame viewFrame = ViewFrame.create(this).with(new MyView());

    @Override
    public void onEnable() {
        viewFrame.register();
        getServer().getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onChat(AsyncPlayerChatEvent event) {
        viewFrame.open(MyView.class, event.getPlayer());
    }
    
}
```

For closing a view, there are three different functions: two are conteext-confined and one is global.
* `context.closeForPlayer(...)` only closes for the player participating in an interaction, e.g. if the player clicks on an item and you use this function it will close only for the player who interacted with the item.
* `context.closeForEveryone(...)` closes inventory for all viewers in that context, e.g. if the player clicks on an item and you use this function it will close for all players in that context (for shared contexts)
* `view.closeGlobally(...)` closes the root, this function is not available through the context but in the scope of the view, that is, if you have access to the view instance you can access it. Closes for all contexts, all players in the server that's viewing this inventory

As soon as the player closes the view's inventory the global function `onClose` is called.
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onClose(CloseContext close) {
        // do something on close
    }

}
```

It is possible to prevent the inventory from being closed by canceling the context.
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onClose(CloseContext close) {
        close.setCancelled(true);
    }

}
```

## Next Topics
See also about [Interaction Handling](Interaction-Handling) to handle player interactions on your recently created items!