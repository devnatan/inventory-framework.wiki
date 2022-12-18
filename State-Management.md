* How states work internally

State Types
* [Mutable State](#mutable-state)
* [Computed State](#computed-state)
* Lazy State
* Initial State
* Primitive State

## Mutable State
The first state of the IF is the mutable state, the "mutable" is not explicit in its declaration because the developer is expected to use a mutable state most of the time.

This state has atomic update and can be used for anything whose update will update the inventory container.

```java
<T> State<T> state(T initialValue);
```

###### Example of using a mutable state for a counter value
```java
private final State<Int> counter = state(0);
```

## Computed State
A computed state, is a state whose value that is returned when there is an attempt to obtain the value of that state is computed from its initial value.

The declaration is similar to the mutable state one except it asks for a `Supplier` instead of a static initial value.

*To differentiate a computed state from other types of state, the computed state always asks for a `Supplier` as its value.*

```java
<T> State<T> state(Supplier<T> value);
```

###### Example of a computed state whose value is random each time it is retrieved
```java
final State<Int> randomInt = state(ThreadLocalRandom.current()::nextInt);

randomInt.get(...); // some random int value
randomInt.get(...); // some random int value
```