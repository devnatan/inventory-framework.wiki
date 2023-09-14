Navigating between views using InventoryFramework is pretty simple and straightforward, but there's some "little things" that you must understand about Data Transitivity and Shared Contexts before really diving into it.

* [Basic Usage](#basic-usage)
* [`openForPlayer` vs. `openForEveryone`](#openforplayer-vs-openforeveryone)
* [Creating Flows with `back()` and `onResume`](#creating-flows-with-back-and-onresume)
  * ["Welcome Back" message on resume](#welcome-back-message-on-resume)
  * [Considerations about `back()`](#considerations-about-back)
  * [Deep context history checks with `canBack()`](#deep-context-history-checks-with-canback)
* [Understaing Data Transitivity](#initial-data-transitivty)

## Basic Usage

Let's get started with the most basic usage of navigation between views, we have the following views:

#### "A" view with a DIAMOND item on it that navigates to "B";

<img width="348" alt="Screenshot 2023-09-13 at 21 21 44" src="https://github.com/DevNatan/inventory-framework/assets/24600258/b7b03f49-5861-4bb9-b602-e4603272a7b5" align="right">

```java
// A.java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("A");
}

@Override
public void onFirstRender(RenderContext render) {
    // Moves player to "B" view on click
    render.firstSlot(new ItemStack(Material.DIAMOND))
        .onClick(click -> click.openForPlayer(B.class));
}
```

#### "B" view with a REDSTONE item on it that navigates back to "A";

<img width="348" alt="Screenshot 2023-09-13 at 21 23 01" src="https://github.com/DevNatan/inventory-framework/assets/24600258/527867d5-a341-4fb1-9572-db5ee718082a" align="right">

```java
// B.java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("B");
}

@Override
public void onFirstRender(RenderContext render) {
    // Moves player to back to "A" view on click
    render.firstSlot(new ItemStack(Material.REDSTONE))
        .onClick(click -> click.openForPlayer(A.class));
}
```


#### And how it's working? What we have done?

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/283c7511-9655-45b3-aaaa-0b23a1f9194e" align="right" width="40%">

Take a look inside the `onClick` method of each item, we have a `openForPlayer` method. That method is responsible for opening a view to the player that clicked on the item. Its signature is similar to ViewFrame's `open` but without the view class parameter. Pretty simple.

<br />

## `openForPlayer` vs. `openForEveryone`

You've probably noticed that there is a another function called `openForEveryone`, it's also used to navigate between views, but... For shared contexts. [Learn more about Shared Contexts](Shared-Contexts).

In short, the difference is that: **openForPlayer considers the subject of the context** launched at that moment, that is, if you are opening within an `onClick` the context is `SlotClickContext` whose current player is the one who clicked on the item, then the next view will be displayed for that player.

Now, with shared context and using `openForEveryone`, the next screen **will be opened to all players present in that context**.

## Creating Flows with `back()` and `onResume`

Inventory Framework has a feature that make possible to return to the previous view using a method called `back()`, it's works exactly like a browser history and it's especially useful when...

* You don't know which view the player is coming from;
* Cannot access the view (e.g. `SomeView.class` is not available) so is not possible to use `openForPlayer(...)`)
* Your view can be opened from different views, not just one, so there is no way to directly reference a single view to return.

So let's take a look, we will use a code similiar from [Basic Usage](#basic-usage) topic but replacing `openForPlayer` in "B" view by `back()` and REDSTONE item by a GLOWSTONE_DUST.

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/f67d659f-95e1-4155-bbf1-f742a8e5cd09" align="right" width="40%">

```java
// B.java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("B");
}

@Override
public void onFirstRender(RenderContext render) {
    // Moves player to back to the previous view on click
    render.firstSlot(new ItemStack(Material.GLOWSTONE_DUST))
        .onClick(click -> click.back());
}
```

## "Welcome Back" message on resume

`onResume` is a method that is called when a player comes back from a view that used `back()` to navigate, so:

1. Player go to "B" from "A" using `openForPlayer(B.class)`
2. Player goes back to "A" using `back()`
3. `onResume` is called on "A".

Resume have two parameters: `origin` that called `back()` and `target` that's the view who player is going back to. In our case `origin` context will have "B" as root and `target` will have "A" as root.

You can do cool things with that like changing the title of current view from "A" to "Welcome Back"!!

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/2ed28f0f-ad3d-450b-83cd-b772df109c48" align="right" width="40%">

```java
// A.java
@Override
public void onResume(Context origin, Context target) {
    // Use `target` here since its the current context
    target.updateTitleForPlayer("Welcome back!");
}
```

### Considerations about `back()`

Different from ViewFrame's open, context's `back()` actually opens the view to the player but it doesn't perform rendering, instead, once player uses `openForPlayer` or `openForEveryone` a snapshot of his context is stored internally and when `back()` is called it's resumed exactly the same way it was before so:

* `onOpen` nor `onFirstRender` is called;
* All states will have the same value they had before `open`.

Let's see it in practice, we'll create a counter [state](state-management) that holds a initial int value of **0**, before player get's navigated to "B" view, we'll change the value of this counter to **1**.

```java
private final MutableIntState counterState = mutableState(0);

// B.java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("B");
}

@Override
public void onOpen(OpenContext open) {
    int currentCount = counterState.get(open);

    // This code changes the current title to 
    open.modifyConfig().title("B (count = " + currentCount + ")")
}

@Override
public void onFirstRender(RenderContext render) {
    // Moves player to back to the previous view on click
    render.firstSlot(new ItemStack(Material.GLOWSTONE_DUST))
        .onClick(click -> click.back());
}
```

> We have a [Counter](code-samples#counter) code sample that uses a State Management to create a counter, take a look at it!

#### Checking when a player comes back

## Data Transitivity

Data transitivity during navigation between screens can simplify data resolution so that it is not necessary to re-declare each piece of data at each navigation.

In the ["Opening and Closing" in Basic Usage](Basic-Usage#opening-and-closing) or ["Initial State" in Advanced State Management](Advanced-State-Management) teaches you how to apply initial data when a view is opened, this data disappears when the view closes, however, you can keep it in case of transition from one screen to another.
