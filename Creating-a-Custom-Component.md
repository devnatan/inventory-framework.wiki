TBD

## Watching Internal State Value Change

#### Builder API
```java
.updateOnStateChange(state)
```

#### Components API
There's a helper function in Components API called `watchingStateUpdate` that makes your component automatically update on every state value change.
```java
class MyComponent extends BukkitComponentHandle<...> {
 
    private final MutableIntState someState = watchingStateUpdate(mutableState(1));
}
```