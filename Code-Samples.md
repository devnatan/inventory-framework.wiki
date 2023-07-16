## Counter

<img src="https://github.com/DevNatan/inventory-framework/assets/24600258/861dcf80-523e-43a7-8eb5-0894baedaadc" alt="Preview" align="right" width="30%">

```java
private final MutableIntState counterState = mutableState(0);

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Counter")
        .cancelOnClick()
        .layout("  - # +  ");
}

@Override
public void onFirstRender(RenderContext render) {
    // Current count item
    render.layoutSlot('#')
        // Note the `watch` here, this will update the item when `counterState` gets updated
        .watch(counterState)
        .renderWith(() -> new ItemStack(
                /* type = */ Material.GOLD_INGOT,
                /* amount = */ counterState.get(render)
        ));

    // Decrement button
    render.layoutSlot('-', new ItemStack(Material.ARROW))
        .onClick(counterState::decrement);

    // Increment button
    render.layoutSlot('+', new ItemStack(Material.ARROW))
        .onClick(counterState::increment);
}
```