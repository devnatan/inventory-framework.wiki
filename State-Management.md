* How states work internally
* Mutable State
* Computed State
* Lazy State
* Initial State

## Mutable State
The first state of the IF is the mutable state, the "mutable" is not explicit in its declaration because the developer is expected to use a mutable state most of the time.

This state has atomic update and can be used for anything whose update will update the inventory container.

```java
<T> State<T> state(Supplier<T> initialValue);
```

###### Example of using a mutable state to store the value of a counter
First, we create a `IntState` which is a state type that holds a [`int` primitive data type](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html), with an initial value of `0`.
```java
class IF extends View {

    private final IntState counter = intState(0);

    @Override
    protected void onRender(RenderViewContext render) {
        render.slot(3, item).onClick(counter::increment);
        render.slot(4, item).onClick(counter::decrement);
    }

}
```

## 