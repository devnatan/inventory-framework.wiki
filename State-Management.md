* How states work internally

State Types
* [Mutable State](#mutable-state)
* Computed State
* Lazy State
* Initial State
* Primitive State

## Mutable State
The first state of the IF is the mutable state, the "mutable" is not explicit in its declaration because the developer is expected to use a mutable state most of the time.

This state has atomic update and can be used for anything whose update will update the inventory container.

```java
<T> State<T> state(Supplier<T> initialValue);
```