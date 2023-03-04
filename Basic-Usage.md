Creating views in the Inventory Framework is pretty simple, but of course there are more advanced things to be learned over time. On this page you will learn only the basic functionality of a view.

Let's get started and create a simple view, just create a regular class and extend the `View` class.

<img src="https://user-images.githubusercontent.com/24600258/222913337-bad0e64e-f6f5-4d60-bdc3-7347f44cc8a6.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {
}
```

###### *When there is no explicitly defined configuration for your view, IF creates an inventory using the current platform standards (Bukkit, Sponge, etc)*

Configuration is done through the `onInit(ViewConfigBuilder config)` function, override this function to configure your view.

<img src="https://user-images.githubusercontent.com/24600258/222913542-cb48a56b-3e99-452a-b6f9-800e3be34cfa.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(5);
    }

}
```

<img src="https://user-images.githubusercontent.com/24600258/222914049-7505435d-26f1-4853-8616-308457accadf.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.title("Octopus");
    }

}
```

IF supports several types of inventory, it is also possible to change them in the configuration.

<img src="https://user-images.githubusercontent.com/24600258/222915151-be5dcc80-f668-415e-b77b-e1912a9d1558.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.type(ViewType.HOPPER);
    }

}
```

<br/>

It is possible to conditionally configure inventory title, size and type via the `onOpen` function, which is called before the inventory is displayed or created for a player.

<img src="https://user-images.githubusercontent.com/24600258/222914518-585be02a-97c3-4a13-9529-57ad94bb5ecf.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onOpen(OpenContext ctx) {
        ctx.setTitle("Hi, " + ctx.getPlayer().getName() + "!");
    }

}
```

You can also inherit pre-made configurations from other places to reuse them in your view.

```java
static final ViewConfig defaultConfig = ViewConfigBuilder.create()
    .title("Default title")
    .cancelOnClick();
```

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.inheritFrom(defaultConfig);
    }

}
```

## Adding items

To add items to the inventory, override the `onFirstRender` function and use the methods suffixed with `slot`.

<img src="https://user-images.githubusercontent.com/24600258/222915384-8ec018d3-78e2-4f96-a6b5-b2869b719995.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext ctx) {
        ctx.slot(4, new ItemStack(Material.EGG));
    }

}
```

It is also possible to define the position of the item based on row and column.

<img src="https://user-images.githubusercontent.com/24600258/222915581-81475a4f-99ef-45e8-be13-be95cae4981b.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext ctx) {
        ctx.slot(2, 5, new ItemStack(Material.EGG));
    }

}
```

In case you need to add an item to the first or last slot of the inventory, using the `firstSlot` and `lastSlot`.

<img src="https://user-images.githubusercontent.com/24600258/222915740-ea2e2d68-7cc2-434c-a17b-a0183f086aa2.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext ctx) {
        ctx.firstSlot(new ItemStack(Material.EGG));
	ctx.lastSlot(new ItemStack(Material.EGG));
    }

}
```

Using these functions is **highly recommended** as this function is **based on the container's settings** and is **self-adaptive**, i.e. if you change the type or size of the container or have a conditionally defined size this function **will always set the item in the right place**.

<img src="https://user-images.githubusercontent.com/24600258/222915811-a7ecfec5-600d-4a0d-8d88-cc0364aef8a7.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.type(ViewType.HOPPER);
    }

    @Override
    public void onFirstRender(RenderContext ctx) {
        ctx.firstSlot(new ItemStack(Material.EGG));
	ctx.lastSlot(new ItemStack(Material.EGG));
    }

}
```

Through the `availableSlot` function you can resemble the behavior of the `Inventory.addItem` of Bukkit that sets the item in the next available slot of the inventory.

But, this function does more than just that, it adapts to your view conditions, for example: if you have a layout it sets the item in the next available slot in the layout, now, if you have pagination it sets the item in the next available slot respecting paging limits.

<img src="https://user-images.githubusercontent.com/24600258/222916124-03344bb2-10a0-4c0e-b8ec-c595d07342f4.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.firstSlot(new ItemStack(Material.EGG));
        render.availableSlot(new ItemStack(Material.DIAMOND));
    }

}
```

It is especially useful in cases where there is a series of data to be iterated and defined items from this data.

<img src="https://user-images.githubusercontent.com/24600258/222916309-c3ed8e20-5d94-415c-bd47-b4083a86d2f8.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.slot(1, new ItemStack(Material.EGG)); // will not be ignored in the iteration below

        for (int i = 1; i <= 5; i++) {
            render.availableSlot(new ItemStack(Material.DIAMOND, i));
    }

}
```

# Putting items

To put items in your view, you can put them in the view constructor using the `slot` method. There
are variations of this method you can use, such as:

* ***slot(n)*** at a specified position.
* ***slot(row, column)*** at `row` and the `column` position.
* ***firstSlot()*** in the first slot.
* ***lastSlot()*** in the last slot.
* [***availableSlot()***](https://github.com/DevNatan/inventory-framework/wiki/Learning-the-Basics#available-slot-fill-v254-beta) in the next available slot (like Inventory's addItem)

<img src="https://user-images.githubusercontent.com/24600258/189505445-928e4cb0-6200-4fab-9cab-8df6d9ca29c9.png" alt="Preview" align="right">

```java
import me.saiintbrisson.minecraft.View;

class CoolView extends View {

    public CoolView() {
        super("Scooter Turtle");
        slot(3, 5, new ItemStack(Material.DIAMOND));
    }

}
```

> Slot assignment methods return the position where the item was placed.

# Built-In Options

The Inventory Framework aims to make your life easier when discussing interactions handling,
so there are a number of options you can enable or disable that target specific views.
For example, you can cancel the click on the entire view just by changing the `cancelOnClick` option.

| Property name              | Default Value | Description                                                                                                                                                                                                                           |
|----------------------------|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| cancelOnClick              | `false`       | Enabling will cancel every click in the view by default. You can do individual treatments per slot using contexts (this will be explained later), by disabling this click so only clicks that are not in that slot will be cancelled. |
| cancelOnShiftClick         | `true`        | Cancels when the player tries to shift-click items within the view's inventory.                                                                                                                                                       |                                                                                                                                                      |
| cancelOnPickup             | `true`        | Cancels picking up items while the view's inventory is open.                                                                                                                                                                          |
| cancelOnDrop               | `true`        | Cancels item drops while the view's inventory is open.                                                                                                                                                                                |
| cancelOnClone              | `true`        | Cancels cloning of items using the middle mouse button.                                                                                                                                                                               |
| cancelOnDrag               | `true`        | Cancels dragging items into the view's inventory.                                                                                                                                                                                     |
| closeOnOutsideClick        | `true`        | Closes the view's inventory when the player clicks outside the inventory.                                                                                                                                                             |
| cancelOnMoveOut            | `true`        | Cancels when a player tries to move items from the view's inventory to the player's inventory.                                                                                                                                        |

All these options can be handled by the developer himself through the View handlers.

# Handling player click
Detect when a player has clicked on an item in your view, in the view itself, outside of it or even in the player's own inventory.

### For a specific item

<details>
    <summary>Click to see IN-GAME preview</summary>
    
</details>

<table>
<thead>
<th>Code</th>
<th>Preview</th>
</thead>
<tbody>
<tr>
<td>

```java
super(3, "Scooter Turtle");
setCancelOnClick(true);

slot(2, 5, new ItemStack(Material.DIAMOND))
  .onClick(click -> click.getPlayer().sendMessage("Clicked on diamond"));
```

</td>
<td>

<img src="https://i.imgur.com/jJ0Wn0m.gif" alt="Preview" width="100%">

<br/>

</td>
</tr>
</tbody>
</table>

### On any item

<details>
    <summary>Click to see IN-GAME preview</summary>
    <img src="https://i.imgur.com/H6ELOt0.gif" alt="Preview">
</details>

```java
import me.saiintbrisson.minecraft.View;

class CoolView extends View {

    public CoolView() {
        super(3, "Scooter Turtle");
        setCancelOnClick(true);

        slot(2, 4, new ItemStack(Material.DIAMOND));
        slot(2, 6, new ItemStack(Material.PAPER));
    }

    @Override
    protected void onClick(ViewSlotClickContext click) {
        click.getPlayer().sendMessage(String.format("Clicked at %d", click.getSlot()));
    }

}
```

### On the player inventory

<details>
    <summary>Click to see IN-GAME preview</summary>
    <img src="https://i.imgur.com/N44YMYv.gif" alt="Preview">
</details>

```java
import me.saiintbrisson.minecraft.View;

class CoolView extends View {

    public CoolView() {
        super(3, "Scooter Turtle");
        setCancelOnClick(true);

        slot(2, 5, new ItemStack(Material.DIAMOND));
    }

    @Override
    protected void onClick(ViewSlotClickContext click) {
        click.getPlayer().sendMessage(String.format(
            "Clicked on %s", 
            click.isOnEntityContainer() ? "player inventory" : "view"
        ));
    }

}
```

# Rendering Function

In the constructor, you don't have the player object that is viewing the inventory available if you
want to use it (unless you use the item's rendering functions, which we'll explain later) so we need
to use our view's `onRender` rendering function to get that.

```java
public final class MyView extends View {

    public MyView() {
        super(3, "Scooter Turtle");
    }

    @Override
    public void onRender(ViewContext context) {
        // ...
    }

}
```

Any function present in the constructor can be used through the `ViewContext`, both of which
extend `VirtualView` which provides the methods. The difference is that these functions **will only
apply to the player in that context**.

With that, we can send a message to the player when the inventory is rendered for him.

```java
public final class MyView extends View {

    public MyView() {
        super(3, "Scooter Turtle");
    }

    @Override
    public void onRender(ViewContext context) {
        final Player player = context.getPlayer();
        player.sendMessage("Hi, " + player.getName() + "!");
    }

}
```

# State Management

View state handling is used to store data that can only be accessed within the view, this is necessary for you to define how items will be presented to the player.

View state is defined per context, each context has its own state and this state is shared between child contexts (e.g. slot contexts).

For this we have following functions:
* `get(key)` Gets a state value.
* `set(key, value)` Sets a state value.

```java
private static final String MICHAEL_KEY = "michael";

context.set(MICHAEL_KEY , "jackson");
context.get(MICHAEL_KEY); // "jackson"
```

Also we have `get(key, { defaultValue })` that gets the value of a stateor returns the default parameter if that property has not been set.
```java
private static final String MICHAEL_KEY = "michael";

context.get(MICHAEL_KEY, () -> "none"); // "none"

...
context.set(MICHAEL_KEY, "beat it")
context.get(MICHAEL_KEY, () -> "none"); // "beat it"
```

Is possible remove state as well
```java
private static final String MICHAEL_KEY = "michael";

context.get(MICHAEL_KEY); // null
context.set(MICHAEL_KEY, "dirty diana")
context.get(MICHAEL_KEY); // "dirty diana"

...
context.remove(MICHAEL_KEY);
context.get(MICHAEL_KEY); // null
```

## Basic usage
In the example below we use state to determine which message will be displayed to the player depending on which item he clicks.

* Clicks on the diamond, the message will be set to "diamond".
* Clicks on the gold bar, the message will be set to "gold ingot".
* Don't clicked on any, the message will be "none".

<details>
    <summary>Click to see IN-GAME preview</summary>
    <img src="https://i.imgur.com/vWiEkO9.gif" alt="Preview">
</details>

```java
import me.saiintbrisson.minecraft.View;

class CoolView extends View {

    // our message property key
    private static final String MESSAGE_KEY = "message";

    public CoolView() {
        super(3, "Scooter Turtle");
        setCancelOnClick(true);

        availableSlot(Material.DIAMOND).onClick(click -> click.set(MESSAGE_KEY, "diamond"));
        availableSlot(Material.GOLD_INGOT).onClick(click -> click.set(MESSAGE_KEY, "gold ingot"));
    }

    @Override
    protected void onClick(ViewSlotClickContext click) {
        final String message = click.get(MESSAGE_KEY, () -> "none");
        
        click.getPlayer().sendMessage("Clicked on " + message);
    }

}
```

## Transivity
The context state is transitive, that is, all other context types generated from it will inherit this state, this allows us to access any state in any handler. We can set a state on the first render and get it later.

<details>
    <summary>Click to see IN-GAME preview</summary>
    <img src="https://i.imgur.com/zWstqHs.gif" alt="Preview">
</details>

```java
import java.util.UUID;

import me.saiintbrisson.minecraft.View;

class CoolView extends View {

    private static final String PLAYER_KEY = "player";

    public CoolView() {
        super(3, "Scooter Turtle");
    }

    @Override
    protected void onRender(@NotNull ViewContext render) {
        render.set(PLAYER_KEY, render.getPlayer().getUniqueId());
    }

    @Override
    protected void onClick(ViewSlotClickContext click) {
        click.getPlayer().sendMessage(String.format(
            "Hello, %s!",
            click.<UUID>get(PLAYER_KEY).toString()
        ));
    }

}
```

## Pre-populated state
As we saw earlier, it is possible to cancel the opening of a view through the `onOpen` event.

But this event is kind of useless if we only have information about it's context, so it's possible to prepopulate the state of a context before it's opened, in the view's opening function, this data passed as a parameter will be available throughout the context's lifecycle until the moment it is removed.

In the example below, the view will only be opened to the player if a previously defined condition is satisfied.

```java
import me.saiintbrisson.minecraft.View;

class ConditionalView extends View {

    public static final String CONDITION_KEY = "can-see";

    public ConditionalView() {
        super(3, "IF is awesome");
    }
   
    @Override
    protected void onOpen(ViewContext open) {
        // fallbacks to "false" if not set
        boolean satisfied = open.get(CONDITION_KEY, () -> false);
        if (satisifed)
            return;

        open.setCancelled(true);
        open.getPlayer().sendMessage("Sorry, but you cannot open this view.");
    }
}
```

Somewhere in code far away
```java
boolean canSee = true;

Map<String, Object> data = new HashMap<>();
data.set(ConditionalView.CONDITION_KEY, canSee);

viewFrame.open(ConditionalView.class, player, data);
```

## Real World example
In production code, understanding how the state of a view should be composed is extremely important, since the **View is only a presentation layer**, it was **not made for data manipulation**.

Imagine that we need to display a player's profile data in a view, for this, we will need to have the player's profile available in the view that we will get from our Profile service.

```java
import me.saiintbrisson.minecraft.View;

class UserProfileView extends View {
 
    // we'll store the user profile on state
    private static final String PROFILE_KEY = "profile";

    public UserProfileView(ProfileService profileService) {
        super(3, "User Profile");
    }

}
```

Now we'll get the player's profile before the view is rendered for him.
```java
@Override
protected void onOpen(OpenViewContext open) {
    UUID playerId = open.getPlayer().getUniqueId();
    Profile profile = profileService.getProfile(playerId);

    open.set(PROFILE_KEY, profile);
}
```

That way we will have the player profile already available in our state. 
But, we can prevent the view from being opened if there is an error while getting the player's profile from our service.

```java
private void onProfileFetchError(ViewContext context, Exception error) {
    context.getPlayer().sendMessage("An error ocurred while fetching your profile: " + error);

    // will prevent view from being opened to the player
    context.setCancelled(true);
}

@Override
protected void onOpen(OpenViewContext open) {
    open.setErrorHandler(this::onProfileFetchError);

    UUID playerId = open.getPlayer().getUniqueId();
    Profile profile = profileService.getProfile(playerId);

    open.set(PROFILE_KEY, profile);
}
```

Now that we have the profile data, we ensure that the view is not opened if something goes wrong while getting the player's profile, we can go to the presentation.

Create an extension to help reduce code, this will give you the current player profile.

```java
private Profile getProfile(ViewContext context) {
    return context.get(PROFILE_KEY);
}
```

Now we have the profile available to define our items
```java
@Override
protected void onRender(ViewContext render) {
    Profile profile = getProfile(render);

    // ...
}
```

One thing you might have noticed is the title of the view. Usually in these types of views that show information about a specific subject, the title of the inventory is adapted for the player who is viewing to know which profile he is accessing.

It is possible to change the title of the inventory that will be displayed even before it is rendered to the player in the pre-open handler itself.

The code below will make the title of the view open to the player contain the name of the owner profile displayed.

```java
@Override
protected void onOpen(OpenViewContext open) {
    // ... previously loaded profile data ...
    open.setContainerTitle(String.format(
        "Profile of %s", 
        profile.getOwnerName()
    ))
}
```

# What's a View Context?

A viewing context that is also the representation of an inventory but only for a specific entity,
the player, that is, any change in context will only apply to the entity that is present in that
context.

To better understand, the **View is a persistent inventory**, the **context is not persistent**, but
has the same functionality as a View.

# Opening and closing view to player

To open a inventory view you can use `ViewFrame.open`.

```java
viewFrame.open(player,YourView.class);
```

If you have a View instance in hand you can use the `open` without the View class.

```java
view.open(player);
```

You can pass data that will be transitive in the player's context throughout the context's lifecycle
or until removed.

```java
view.open(player,new HashMap<String,Object>(){{
        put("key","value");
        }});
```

While in one context, there is a shortener method that takes the player itself as a parameter to the opening method,
so you don't need to pass anything other than the target view you want to open.

```java
viewContext.open(view);
        viewContext.open(view,data);
```

If you want to reuse the data from the current context in other views, for example: a user that was defined only once
to save resources, use the `transitiveData` parameter of the open function to transfer the data from your current
context
to the next, which will open.

```java
viewContext.open(view,true);

// You can still use custom data, which will be merged with the current data.
viewContext.open(view, data, true);
```

To close an inventory view you can use `View#close`, but pay close attention... This will close the
inventory for all players who have been viewing that inventory.

```java
view.close();
```

You can only close the inventory given to a player if you have his context in hand.

```java
context.close();
```

# Registering our views

After making our view, we need to initialize our facade class and register our views.

```java
public final class MyPlugin extends JavaPlugin {

    private ViewFrame viewFrame;

    @Override
    public void onEnable() {
        // initialize our facade class and register our views
        viewFrame = ViewFrame.of(this, new MyView()).register();
    }

}
```

You can use builder pattern as well

```java
ViewFrame.of(this).with(new MyView()).register();
```

> The `register` function can only be called once! If you want to dynamically register views use `addView` instead.

To open our view, we need to call the facade method.

```java
// opens "MyView" to the player.
viewFrame.open(MyView.class,player);
```

# Available Slot Fill

It is possible to add items to the view without having to explicitly define a slot for it.

```java
availableSlot(...)
```

You can known where it will be positioned by retrieving it's slot.

```java
int slot=availableSlot(...).getSlot();
```

The signature of this function is exactly the same as `slot`, handle it the same way, but it has some internal
differences that you need to know.

#### Runtime position discovery

As you may know the IF allows you to organize items in the inventory in several ways, that is, there are times when the
IF only determines the position the item will remain in the view's inventory once the view is rendered.

And this leads to some nuances of this function which are these:

* Using `availableSlot` on context scope;
* Working with layouts;
* Can be used in paginated views?

These questions are answered in the function's documentation in case you want to take a look, but let's get to them here
anyway.

#### How it works internally

When `availableSlot` is used and the IF realizes that the item will only be able to be defined during rendering, it
assigns this item a special slot called `AVAILABLE_SLOT`, and internally, when an item has this slot defined, it means
that the correct slot will only be assigned to it during view resolution.

#### Layouts

For layouts, the available slot will be the first available position in the layout.

```java
setLayout(
        "XXXXXXXXX",
        "XOOOOOOOX",
        "XXXXXXXXX"
        );

        availableSlot(...);
```

The first slot available in this layout is `10`, so the item will be placed on slot 10.

#### Pagination

When we are working with pagination, the rules for where the item will be positioned are the same if the pagination uses
layouts.

```java
setSource(Arrays.asList("A","B"))

        setLayout(
        "XXXXXXXXX",
        "XOOOOOOOX",
        "XXXXXXXXX"
        );

        availableSlot(...);
```

The first slot available in this layout is `10`, so the item will be placed on slot 10, and, all pagination source will
be rendered **after** this item, that is, all paginated items will be pushed to the next layout slots.

But pay attention to one thing: pagination is unique and availableSlot is a special feature, so pagination will always
take precedence over anything else, just in case you have a whole page full of items and there is no more space to fill
that item whose slot has been set automatically, an exception will be thrown.

# Context History

Contexts are temporary states that last between opening your container and closing your container, normally invalidated
when closed. As of v2.5.4 IF allows you to keep the state of a saved context so it can be resumed later.

This is very useful if you want to keep data even after the player transitions from one context to another,
in addition to saving resources as the data will not need to be retrieved again.

To use the context history feature you need a combination of context `open` and `back` functions.

## Common Flow
```java
class A extends View {

    public A() {
        slot(1, ...).onClick(click -> click.open(B.class));
    }

}

```

```java
class B extends View {

    public B() {
        slot(1, ...).onClick(ViewContext::back);
    }

}
```

In this example the flow is:

* "A" is open somethow to player;
* Player clicks on item at slot 1 of A;
* "B" opens to player;
* Player clicks on item at slot 3 of "B";
* "A" opens to player;

## Adaptating views with context history

The context history feature has many applications like

**Having a generic back button on all views like**

```java
slot(3,backItem).onClick(ViewContext::back);
 ```

**More direct flows to the player**

Imagine that you have a view and within that view you need that the player has the possibility of returning and that
view can be opened by another two different views. How would you make the return to the player normally? Context data?
Maybe, but this would take some work as you would need to do this for all views that could reference that view.

With context you just use `ViewContext#back` and the player will go back to the view it came from.

**No need to populate any data again because they will already be available**

In the example we have a view that does the following:
* Defines an item at slot 4 that may or may not be displayed referenced as `ITEM_REF` depending on state of `SHOWING_KEY`.
* Defines an item at slot 1 that when clicked changes the visibility state `SHOWING_KEY`.
* Defines an item at slot 5 that when clicked will go to another screen.

The functionality is very straightforward, when item 1 is clicked, the state will be changed, and through the reference 
applied to item 4 with `ref` the slot will be updated using the current state.

```java
package me.awesomedev.flow1;

import me.awesomedev.flow2.B;

class A extends View {

    private static final String SHOWING_KEY = "showing";
    private static final String ITEM_REF = "ref";

    public A() {
        slot(1).onClick(click -> {
            toggleShowingState(click);
            click.ref(ITEM_REF).updateSlot();
        });

        slot(4).ref(ITEM_REF).onRender(render -> render.setItem(isShowingItem(render) ? null : item));
        slot(5).onClick(click -> click.open(B.class));
    }
    
    private boolean isShowingItem(ViewContext context) {
        return context.get(SHOWING_KEY, () -> false);
    }

    private void toggleShowingState(ViewContext context) {
        context.set(SHOWING_KEY, !context.get(SHOWING_KEY, () -> false));
    }

}
```

But what does this have to do with context history!?

It's quite simple, notice that in slot 5 there is an item that will take you to another screen.

```java
package me.awesomedev.flow2;

import me.awesomedev.flow1.A;

public class B extends View {
    
    B() {
        slot(1).onClick(click -> click.open(A.class));
    }
    
}
```

And on this screen there is an item that will return to view A, however, when returning to view A the state will no 
longer be the same as the player defined. For this problem to be solved we will use the context history to back.

```java
slot(1).onClick(ViewContext::back);
```

Now when the player clicks on the item and goes back to stream A, the state will remain as the player set it before.

## Implementation Details
Technical details are available in the function documentation.