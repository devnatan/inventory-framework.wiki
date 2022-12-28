Shared contexts are contexts whose container (inventory), its display, is shared among multiple players, any change to that context is propagated to all players that are linked to it.

**Shared contexts are only supported from version 2.5.0 onwards.**

## Creating a shared context
There are two ways to create a shared context:
* Linking it directly to a specific group of players through `open`.
* Preparing the context to receive a group of players before opening it, via `prepare`.

The difference between both is that: preparing and opening a context are different things, from the moment a context is opened for one or more players it becomes a **closed context**. That is, he cannot receive more players than he already has.

Preparing a context means that it is an **open context** and while it is a open context, it can receive an unlimited number of players until it is displayed to one of those players and becomes a closed context.