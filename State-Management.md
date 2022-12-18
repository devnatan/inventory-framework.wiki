TBD

* [Mutable State](#mutable-state)
* [Computed State](#computed-state)
* [Lazy State](#lazy-state)
* [Initial State](#initial-state)
* [Primitive State](#primitive-state)

## Mutable State

The first state of the IF is the mutable state, the "mutable" is not explicit in its declaration because the developer is expected to use a mutable state most of the time.

This state has atomic update and can be used for anything whose update will update the inventory container.

```java
<T> State<T> state(T? initialValue);
```

###### Example of using a mutable state for a counter value

```java
State<Int> counter = state(0);
```

## Computed State

A computed state, is a state whose value that is returned when there is an attempt to obtain the value of that state is computed from its initial value.

The declaration is similar to the mutable state one except it asks for a `Supplier` instead of a static initial value.

*To differentiate a computed state from other types of state, the computed state always asks for a `Supplier` as its value.*

```java
<T> State<T> state(Supplier<T?>! value);
```

###### Example of a computed state whose value is random each time it is retrieved

```java
State<Int> randomInt = state(ThreadLocalRandom.current()::nextInt);

randomInt.get(...); // some random int value
randomInt.get(...); // some random int value
```

## Lazy State

A lazy state is one whose value is only set the first time some object tries to get the value of that state.

In short, you define what the value will be, try to get the value, and the value obtained from there will be the value that will be obtained in subsequent calls to get the value of the state.

```java
<T> State<T> lazyState(Supplier<T?>! value);
```

## Initial State

The initial state is a **immutable state** whose value is defined during the creation of the object that holds it.

For example: if the object that holds it is a ViewContext, the initial value of that state will be the initial data defined during the creation of the context, that is, when the view that the context originated from is opened for a player.

```java
<T> State<T> initialState(String! key);
```

Initial states are immutable, calling `set` will throw an error.
```java
someId.set("github", context); // ERROR!! - ImmutableStateException
```

###### Example of using the initial state to store the id of an object initially defined when opening a context container

```java
State<String> someId = initialState("some-id");
```

How `someId` is defined: before context creation, on open.
```java
class MyAwesomeView extends View {

    private static final String SOME_ID = "some-id";

    final State<String> someId = initialState(SOME_ID);

}
```

Set it on open through initial data map.
```java
viewFrame.open(
    MyAwesomeView.class, 
    ImmutableMap.of(MyAwesomeView.SOME_ID, "github")
);
```

Then the initial value of `someData` will **ALWAYS** be "github".
```java
someId.get(...); // "github"
```

## Primitive State

Primitive type states are nothing more than states whose value is a pure primitive state, unlike other states whose value type is defined from the generic type assigned to them, for example: `Integer` in `State<Integer>`. 

###### Example of a int primitive state

```java
State<Int> myInt = state(0);
IntState myInt = intState();
```

There are pimitive states for all Java primitive data types, the default for them is `primitive type name` + `state`, e.g.: `long` will be `longState`.

If there is a logical initial value for these primitive types, it will be assigned to them automatically.