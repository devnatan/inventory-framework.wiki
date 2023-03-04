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

###### As soon as you register a ViewFrame it is available in Bukkit's ServicesManager in case you need to access it from elsewhere.

### Open
Now you can open your view for a player, for that, access your ViewFrame instance and call the `open` function.
```java
viewFrame.open(MyView.class, player);
```

The example below opens MyView for the player every time he writes something in the chat.
```java
final class MyPlugin extends JavaPlugin implements Listener {

    // Move to a final value to use it later
    private final ViewFrame viewFrame = ViewFrame.create(this)

    @Override
    public void onEnable() {
        viewFrame.with(new MyView()).register();
        getServer().getPluginManager().registerEvents(this, this);
    }

    @EventHandler
    public void onChat(AsyncPlayerChatEvent event) {
        viewFrame.open(MyView.class, event.getPlayer());
    }
    
}
```

There is a function called `unregister` in ViewFrame for dynamic unregistering, it is not necessary that you call it in `onDisable` the IF already does it automatically.

### Close
There are three different functions for closing a view, two are for context and one is for global.
* `context.closeForPlayer(...)` only closes for the player participating in an interaction, e.g. if the player clicks on an item and you use this function it will close only for the player who interacted with the item.
* `context.closeForEveryone(...)` closes inventory for all viewers in that context, e.g. if the player clicks on an item and you use this function it will close for all players in that context (for shared contexts)
* `closeRoot(...)` closes the root, this function is not available through the context but in the scope of the view, that is, if you have access to the view instance you can access it. Closes for all contexts, all players in the server that's viewing this inventory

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