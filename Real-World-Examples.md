## Counter

```java
private final MutableIntState counterState = mutableIntState();

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Counter").cancelOnClick();
}

@Override
public void onFirstRender(RenderContext render) {
    render.slot(2, 3, new ItemStack(Material.ARROW)).onClick(counterState::decrement);
    render.slot(2, 7, new ItemStack(Material.ARROW)).onClick(counterState::increment);
    render.slot(2, 5)
        .watch(counterState)
        .onRender(() -> new ItemStack(Material.GOLD_INGOT, counterState.get(render)));
}
```