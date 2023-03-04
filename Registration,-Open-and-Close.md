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