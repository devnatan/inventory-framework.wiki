**Scheduled Updates** is a built-in feature of the Inventory Framework that allows developers to automatically refresh any view at fixed intervals — essentially, it “calls update() every X ticks.”

## Configuration

Scheduled updates are defined in the [view configuration](configuration-guide) using the `onInit` method.
Use the `scheduleUpdate` setting to specify the update interval (in ticks).

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(intervalInTicks);
}
```

## Code Examples

Automatic update every 1 second (20 ticks)
```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(20L);
}
```

Since auto-update just updates the view, dynamically-rendered items will react to this update.\
The example below uses [Dynamic Item Rendering](Basic-Usage#rendering-dynamic-items) and [Advanced State Management](Advanced-State-Management).
```java
private final MutableIntState counterState = mutableState(0);

@Override
public void onInit(ViewConfigBuilder config) {
    config.scheduleUpdate(20L);
}

@Override
public void onFirstRender(RenderContext render) {
    render.firstSlot().renderWith(() -> new ItemStack(
            /* type = */   Material.DIAMOND, 
            /* amount = */ counterState.increment(render)
    ));
}
```

## How It Works Internally

There is a global scheduler for all scheduled updates for all contexts in a view.

When a new player opens a view, this view is added to a collection of lists of this scheduler responsible for the automatic update that every certain period of time executes the `update()` function of all the contexts currently present in the view.

* The trigger for the internal scheduler to run the automatic update is the beginning of a new player's view `onOpen`.
* When a player closes a view, if its context is considered invalid (there is no other viewer in the same context), also applying to all other contexts present in that view, the scheduler is interrupted.
