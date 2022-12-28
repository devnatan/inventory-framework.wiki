Shared contexts are contexts whose container (inventory), its display, is shared among multiple players, any change to that context is propagated to all players that are linked to it.

**Shared contexts are only supported from version 2.5.0 onwards.**

## Creating a shared context
There are two ways to create a shared context:
* Linking it directly to a specific group of players through `open`.
* Preparing the context to receive a group of players before opening it, via `prepare`.

#### Confined Context

The difference between both is that: preparing and opening a context are different things, from the moment a context is opened for one or more players it becomes a **confined context**. That is, he cannot receive more players than he already has.

```java
// `open` returns a MyView instance, and not a context so you won't have access to it anyway.
viewFrame.open(MyView.class, list of players);
```

#### Unconfined Context

Preparing a context means that it is an **unconfined context** and while it is unconfined, it can receive an unlimited number of players until it is displayed to one of those players and becomes a confined context.

```java
// `prepare` returns a ViewContext instance, you can add multiple players before displaying it.
UnconfinedViewContext context = viewFrame.prepare(MyView.class);

context.addViewer(player1);
context.addViewer(player2);

// do something with context

viewFrame.open(context);
```