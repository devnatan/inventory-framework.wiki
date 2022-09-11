# InitializationException
This exception is thrown because it is not allowed to call functions that change the nature of the view after its 
initialization, and it signals that the called function should not be in a handler but in the view's constructor.

For example, `setLayout` can only be used on initialization, if you call it after view initialization (outside constructor)
an InitializationException will be thrown.
```java
class MyView extends View {
    
    MyView() {
        setLayout(...); // ✅ DO!! Set layout on initialization
    }
    
    @Override
    public void onRender(ViewContext renderContext) {
        setLayout(...); // ❌ DONT!! Set layout on first render, in root scope - Throws InitializationException
    }
    
}
```

There are cases where functions are available in context, that is, hybrid functions that can be used either in a global 
scope of the view or in a scope isolated from the context. So you should use the context for this function and not the view.
```java
class MyView extends View {
    
    MyView() {
        setLayout(...); // ✅ DO!! Set layout on initialization
    }
    
    @Override
    public void onRender(ViewContext renderContext) {
        renderContext.setLayout(...); // ✅ DO!! Set layout on first render, in context scope
    }
    
}
```

# InventoryModificationException
Thrown when a method explicitly needs to specify that it will directly modify the view's
container when executed, that method is overridden by implementations whose direct modification
of the container is not allowed, throwing an exception.