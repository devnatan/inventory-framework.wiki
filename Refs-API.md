Refs API allows you to assign a reference to a component in a context, that is a useful since components are not directly accessible. 

###### *Refs API is experimental and is not subject to the general compatibility guarantees given for the standard library: the behavior of such API may be changed or the API may be removed completely in any further release.*

## Introduction

Refs API is a very simple API that creates a link to a component. A common use case of Refs API is: I have a component X in my view, specified in `onRender` and I want to update it on some other handler like `onClick`, how do I do it?

First, let's see the a Ref signature.
```java
/**
* Creates a new unassigned reference instance.
*
* @return A new unassigned {@link Ref} instance.
* @param <E> Type of the element hold by this reference.
* @see <a href="https://github.com/DevNatan/inventory-framework/wiki/refs-api">Refs API on Wiki</a>
*/
@ApiStatus.Experimental
protected final <E> Ref<E> ref() {
    return new RefImpl<>();
}
```