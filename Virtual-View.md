Straight to the point, VirtualView is basically an entity that contains items within it. Technically speaking this is the representation of a VirtualView.

```kotlin
interface VirtualView {

    val items: Array<Item>

}
```

In Inventory Framework, we have two layers of VirtualView: the context and the context root. The context root is the class that extends the view variations, which is what the developer extends to create a custom view.

Contexts are just called context, nothing special, internally they are represented as "ViewContext", they are also a VirtualView, so you understand that each context has its own items. 

When a player opens a view container he is assigned his own context, so each player can have his own grid of items that will be displayed only to him because these items are tied to his context. In the case of shared contexts, all players who are linked to that context view items and context updates simultaneously, almost synchronously.

## What's the point of the root having its own items and context other items?
There you have it, the items defined at the root are 100% static, completely unmodifiable, these items are those defined in the view's constructor, during its initialization.

```kotlin
class MyView : View { 

    init {
        slot(1, item) // Unmodifiable
    }

}
```