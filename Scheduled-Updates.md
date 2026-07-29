**Scheduled Updates** is a built-in feature of the Inventory Framework that allows developers to automatically refresh any view at fixed intervals — essentially, it “calls update() every X ticks.”

## Configuration

Scheduled updates are defined in the [view configuration](configuration-guide) using the `onInit` method.\
Use the `scheduleUpdate` setting to specify the update interval in ticks.

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(intervalInTicks);
}
```

## Example Usage

**Example:** Automatically update the view every 1 second (20 ticks):

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(20L /* ticks */);
}
```

Since scheduled updates only trigger a view update, dynamically rendered items will automatically react to these updates.

The example below demonstrates [Dynamic Item Rendering](basic-usage#rendering-dynamic-items) and [State Management](state-management).

<img src="https://github.com/user-attachments/assets/40911188-d6a2-4eb5-aa49-58bb6a33a05f" align="right" />

```java
private final MutableIntState counterState = mutableState(0);

@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(20L /* ticks */);
}

@Override
public void onFirstRender(RenderContext render) {
    render.firstSlot().renderWith(() -> new ItemStack(
            /* type = */   Material.DIAMOND, 
            /* amount = */ counterState.increment(render)
    ));
}
```

## Global Trigger

When scheduled updates are enabled for a view, the global `onUpdate` trigger is automatically invoked each time the view’s scheduled update interval elapses.

This allows you to execute recurring logic (e.g., dynamic data updates, or timed effects like changing items) without manually managing timing yourself.

If you need the interval to change at runtime, or the ability to pause/resume updates, use a [Timer State](state-management#timer-state) instead of a fixed tick count — pass it to `scheduleUpdate` the same way:

```java
private final TimerState timerState = timerState(20L);

@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(timerState);
}
```

```java
@Override
public void onInit(ViewConfigBuilder config) {
    // Schedules every 20 ticks
    config.scheduleUpdate(20L);
}

@Override
public void onUpdate(Context context) {
    // Called automatically every 20 ticks
}
```

## Internal Mechanics

A global scheduler manages all scheduled updates across views.

When a player opens a view, it is added to the scheduler’s task list.\
At each interval, the scheduler executes the `update()` method for all active view contexts.

* The scheduler is initialized when a new player's view triggers `onOpen`.
* When a player closes a view, if its context becomes invalid (i.e., no other viewers share it), the scheduler stops executing updates for that context.