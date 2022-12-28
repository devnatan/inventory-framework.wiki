Shared contexts are contexts whose container (inventory), its display, is shared among multiple players, any change to that context is propagated to all players that are linked to it.

* [Creating a shared context](#creating-a-shared-context)
* [What happens in a shared context](#what-happens-in-a-shared-context)
* [States in shared contexts](#states-in-shared-contexts)

###### Shared Contexts API is experimental and is not subject to the general compatibility guarantees such API may be changed or may be removed completely in any further release.

## Creating a shared context
There are two ways to create a shared context:
* Linking it directly to a specific group of players through `open`.
* Preparing the context to receive a group of players before opening it, via `prepare`.

#### Confined Context

The difference between both is that: preparing and opening a context are different things, from the moment a context is opened for one or more players it becomes a **confined context**. That is, he cannot receive more players than he already has.

```java
// `open` returns a MyView instance, and not a context so you won't have access to it anyway
viewFrame.open(MyView.class, list of players);
```

#### Unconfined Context

Preparing a context means that it is an **unconfined context** and while it is unconfined, it can receive an unlimited number of players until it is displayed to one of those players and becomes a confined context.

```java
// `prepare` returns a ViewContext instance, you can add multiple players before displaying it
UnconfinedViewContext context = viewFrame.prepare(MyView.class);

context.addViewer(player1);
context.addViewer(player2);

...

viewFrame.open(context);
```

The biggest advantage of shared contexts is that you can do whatever you need to with it before it is displayed and registered.

## What happens in a shared context

Anything you do in a shared context will be propagated to all players linked to it, everything. For example adding an item, removing an item, an update timer, everything is shared up to the internal implementation of the inventory depending on the platform your view was created on.

Even closing the context.
```java
// closes for everyone and invalidates the context
context.close();
```

If you and to close only for the player of a interaction context use `*ForPlayer` instead.
```java
// closes for the player and context is invalidated only if there's no more players on it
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

