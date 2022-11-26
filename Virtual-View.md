Straight to the point, VirtualView is basically an entity that contains items within it. This is a code the representation of a VirtualView.

```kotlin
interface VirtualView {

    val items: Array<Item>

}
```

In Inventory Framework, we have two layers of VirtualView: the context and the context root. The context root is the class that extends the view variations, which is what the developer extends to create a custom view.

```kotlin
class MyView : VirtualView /* root */ { 


}
```

Contexts are just called context, nothing special, internally they are represented as "ViewContext", they are also a VirtualView, so you understand that each context has its own items. 

When a player opens a view container he is assigned his own context, so each player can have his own grid of items that will be displayed only to him because these items are tied to his context. In the case of shared contexts, all players who are linked to that context view items and context updates simultaneously, almost synchronously.

## What's the point of the root having its own items and context other items?
Items defined in the root are directly inaccessible and immodifiable, they can be static or computed, but from the moment they were defined, they can never be removed. These items are those defined in the view's constructor, during its initialization.

```kotlin
class MyView : View { 

    init {
        slot(1, item) // Unmodifiable - static
        slot(1).onRender { ... } // Unmodifiable - computed
    }

}
```

Now, context items are different, in addition to being completely accessible, modifiable, computed or not, they can be dynamic. The developer has full ability to remove and manipulate the context items as he sees fit, that is, because changes to the context items do not pose a risk to the integrity of the view itself.

## Context is Privileged
To understand how the IF works it is important to know that: **the context ALWAYS has priority**.

You saw in the previous topic the explanation of why the context and the root have their own grid of items, and you know that the root items are unmodifiable. But being "unmodifiable" doesn't mean you can't override it.

During rendering, from the size of the view container, the IF needs to determine where each item will be positioned and there are cases where there are position conflicts, for example:

---

*An item has been defined at the root of a shape, we know it is unmodifiable, and in the render function we add a different item via context at that same position.*

The result is: the item that is in the root will be replaced by the item defined in the context, during the rendering function. And that happens because the context ALWAYS has priority regardless of anything else.

## Shared Root
The root is shared, all contexts created must have an origin, which is its root, since both root and context are of the same type VirtualView you must imagine that the context inherits the properties of the root, but this is not completely true.

The root and the context have properties, treatment and ways of functioning that differ, but the context can access the properties of the root as it sees fit if it needs something. Here goes an example:

###### Developer can apply layouts in context, in render function or in root, in constructor
```kotlin

```

## Context Lifetime
Contexts have a specific lifetime, that is, they are created from the moment a player intends to view a view, invalidated when the player intends to stop viewing that view, and destroyed as soon as the view is no longer being viewed.