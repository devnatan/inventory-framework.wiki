There are global and component-specific interaction treatments (items are components).

This will send a message whenever the player interacts with the inventory.
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onClick(SlotClickContext slotClick) {
        slotClick.getPlayer().sendMessage("Clicked on " + slotClick.getClickedSlot());
    }

}
```

Global clicking can be canceled to prevent player interaction with an item.
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onClick(SlotClickContext slotClick) {
        slotClick.setCancelled(true);
    }

}
```

Also called in interactions of the player's own inventory, it is possible to distinguish which inventory was clicked using `isOnEntityContainer()`.
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onClick(SlotClickContext slotClick) {
        if (slotClick.isOnEntityContainer()) {
            // clicked on player inventory (bottom)
        } else {
            // clicked on view inventory (top)
        }
    }

}
```

Items have a series of options related to interaction treatment, it is possible to define them individually for each of them
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext ctx) {
	ctx.firstSlot(new ItemStack(Material.DIAMOND))
	    .onClick(click -> click.getPlayer().sendMessage("Clicked on diamond"));
    }
```

Item individual click handlers can also be cancelled
```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext ctx) {
	ctx.firstSlot(new ItemStack(Material.DIAMOND)).cancelOnClick();
    }
```
