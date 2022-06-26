Views are encapsulated classes that have their entire functioning determined from external events
that are propagated to methods that handle these events within the View itself, making the subject
that created them not have control of what happens within these methods, causing that is impossible,
for example: doing an error handling.

Before version 2.4.1, when errors occurred in Views they simply stopped working, and it was only
possible to detect these errors through logs on the server console.

You can now integrate your error handling mechanisms (like Sentry) to detect these errors and handle
them accordingly.

### Global Error Handler

You can define a global error handler that will work for all Views.

```java
viewFrame.setErrorHandler((ViewContext ctx, Exception error) -> {
        // ...
});
```

Integrate information from the current context to propagate more detailed errors using Log4j's ThreadContext.
```java
private static final Logger LOGGER = LogManager.getLogger(MyViewFrame.class);

viewFrame.setErrorHandler((ViewContext context, Exception error) -> {
    ThreadContext.put("view", context.getView().getClass().getName());
    ThreadContext.put("player", context.getPlayer().getName());
    LOGGER.error("An error ocurred in some view", error);
    ThreadContext.clear();
});
```

### Per-View Error Handler

You can also define error handling that will only work for a specific View.

Assume that you have a View that, if an error occurs in it, you move the player or send a specific
message that something went wrong according to the context of what your View is.

```java
import me.saiintbrisson.minecraft.View;

public final class WhatIsBurdle extends View {

    public WhatIsBurlde() {
        super(...);
        setErrorHandler((context, error) -> {
            context.close();
            context.getPlayer().sendMessage(
                    "Something went wrong, please try again later."
            );
        });
    }

}
```

### Per-Context Error Handler

It is also possible to define error handlers per player context, that is, you can define an error
handler conditionally depending on your context information.

This error handler will work in all contexts belonging to that player in that View.

###### Preventing context errors to be propagated

By default errors in context error handlers are propagated to the View's error handler, you can
prevent this from happening by changing a property of the ViewContext.

```java
viewContext.setPropagateErrors(false);
```