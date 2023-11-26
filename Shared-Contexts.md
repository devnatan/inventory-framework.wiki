Shared Contexts consists of multiple players sharing the same context, therefore, the same inventory.

**What means "sharing the same context"?**

When you open a view for a player, IF creates a context that contains data related to that player and the inventory he is viewing, but **this is exclusive to him**. Each player sees their own inventory created during context creation, with its own items, title, size, etc.

"Shared Context" explores the concept that this created context is not exclusively tied to a single player, but several, thus sharing everything I mentioned above. It's **useful for things like an exchange system**: share a single inventory with players making the exchange.

* [Creating a Shared Context](#creating-a-shared-context)
* [What happens in a shared context](#what-happens-in-a-shared-context)
* [How State Management will work](#how-state-management-will-work)
* [Known Limitations](#known-limitations)
* [`onViewerAdded` & `onViewerRemoved`](#)

###### Shared Contexts API is experimental and is not subject to the general compatibility guarantees such API may be changed or may be removed completely in any further release.

## Creating a Shared Context

First, Shared Context is a concept and not a type of context thus it's a regular context like any other so **a context becomes shared from the moment there is more than one player present in it**.

To create a shared context you need to provide a list of players through ViewFrame's `open`.

```java
// Opens "MyView" to a list of players
viewFrame.open(MyView.class, list of players);
```

## What happens in a shared context

Anything you do in a shared context will be propagated to all players linked to it, everything.

For example adding an item, removing an item, an update timer, everything is shared up to the internal implementation of the inventory depending on the platform your view was created on, even closing the context.

```java
// Closes for everyone and invalidates the context
context.closeForEveryone();
```

If you and to close only for the player of a interaction context use `*ForPlayer` instead.

```java
// Closes for the player and context is invalidated only if there's no more players on it
context.closeForPlayer();
```

## States in shared contexts

As said in other topics many things are shared and that includes states, from the moment a state is shared and as a side effect something updates in the view, this is propagated to everyone.

```java
MutableState<Int> state = mutableState(0);

state.set(4, sharedContext);
```

If you don't want this behavior to occur I recommend that you create individual states and update the state for everyone depending on your condition.
You can get the list of states of a view using `getContexts()`.

