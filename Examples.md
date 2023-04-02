## Counter

```java
private final MutableIntState amountState = mutableIntState(1);

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Amount selector").cancelOnClick();
}

@Override
public void onFirstRender(RenderContext render) {
    render.slot(2, 3, new ItemStack(Material.ARROW)).onClick(amountState::decrement);
    render.slot(2, 7, new ItemStack(Material.ARROW)).onClick(amountState::increment);
    render.slot(2, 5)
        .watch(amountState)
        .onRender(() -> new ItemStack(Material.GOLD_INGOT, amountState.get(render)));
}
```