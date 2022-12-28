States are used to store data from a context. Previously, this data was obtained and defined through the `get/set` of a context using strings as keys, like a map. 

* **Typed**: No more guessing the type every time you get it.
* **Centralized**: Only one way to get status for multiple sources like [shared contexts](Shared-Contexts).
* **Reactive**: Update a state and everything dependent on it automatically update.

> States API is experimental and is not subject to the general compatibility guarantees such API
> may be changed or may be removed completely in any further release.

---

Before you start keep in mind that there are two variations of state: mutable and immutable, by default all states are immutable, and mutable states are explicitly defined by the prefix `Mutable`.

* [Mutable State](#mutable-state)
* [Computed State](#computed-state)
* [Lazy State](#lazy-state)
* [Initial State](#initial-state)
* [Migrating from `get/set` to states](#migrating-from-get-set-to-states)

## Mutable State

The first state of the IF is the mutable state, the "mutable" is not explicit in its declaration because the developer is expected to use a mutable state most of the time.

This state has atomic update and can be used for anything whose update will update the inventory container.

```kotlin
MutableState<Int> counter = mutableState(0)

counter.get(ctx); // 0
counter.set(4, ctx);
counter.get(ctx); // 4
```

## Computed State

A computed state, is a state whose value that is returned when there is an attempt to obtain the value of that state is computed from its initial value.

The declaration is similar to the mutable state one except it asks for a `Supplier` instead of a static initial value.

```java
State<Int> randomInt = computedState(ThreadLocalRandom.current()::nextInt);

randomInt.get(holder); // some random number
randomInt.get(holder); // another random number
```

## Lazy State

A lazy state is one whose value is only set the first time some object tries to get the value of that state.

In short, you define what the value will be, try to get the value, and the value obtained from there will be the value that will be obtained in subsequent calls to get the value of the state.

```java
State<Integer> intState = lazyState(ThreadLocalRandom.current()::nextInt);

randomIntState.get(...); // 54 - from initial computation of random integer ^^
randomIntState.get(...); // 54 - previously defined by the initial computation
```

## Initial State

The initial state is a **immutable state** whose value is defined during the creation of the object that holds it.

For example: if the object that holds it is a ViewContext, the initial value of that state will be the initial data defined during the creation of the context, that is, when the view that the context originated from is opened for a player.

```kotlin
<T> State<T> initialState(String! key)
```

##### Example of using the initial state to store the id of an object initially defined when opening a context container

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
    ImmutableMap.of(SOME_ID, "github")
);
```

Then the initial value of `someData` will **ALWAYS** be "github".
```java
someId.get(holder); // "github"
```

## Migrating from `get/set` to states

All `context.get`s have been replaced by states, so you will no longer use the context as the source of the state, but rather as a reference to it.

<table>
<thead>
<th>Before</th>
<th>After</th>
</thead>
<tbody>
<tr>
<td>

```java
context.get<Integer>("my-awesome-context-key");
```

</td>
<td>

```java
State<Int> myAwesomeState = mutableState(0);
myAwesomeState.get(context);
```

</td>
</tr>
</tbody>
</table>

For initial values, set during view opening for a player were replaced by `initialState`.

The examples below using strings as keys are only supported due to backwards compatibility. It is **not recommended to usekeys** as a way to get the initial state, use a typed value instead.

<table>
<thead>
<th>Before</th>
<th>After</th>
</thead>
<tbody>
<tr>
<td>

```java
context.get<String>("some-initial-data");
```

</td>
<td>

```java
State<String> someInitialState = initialState("some-initial-data");
someInitialState.get(context);
```

</td>
</tr>
</tbody>
</table>

<table>
<thead>
<th>Before</th>
<th>After</th>
</thead>
<tbody>
<tr>
<td>

```java
context.get<User>("user");
```

</td>
<td>

```java
State<User> userState = initialState(User.class);
userState.get(context);
```

</td>
</tr>
</tbody>
</table>