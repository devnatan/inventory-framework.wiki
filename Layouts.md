Layouts are used to organize the items in a view in an orderly way, draw the spaces where the items will be placed. 

Layouts **take precedence over other components** and are also used to determine the position of other components on the screen e.g. pagination. If there is **a view with pagination & layout**, pagination **will use the layout to define the position of the current page items**.

So let's get started, in `onInit()` change the configuration and set the `layout` property

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.layout(...);
}
```

There are some rules that you need to follow before defining a layout:
1. Layout is a `String` array, the size of this array **must be the same number of rows as the inventory**.
2. Each `String` in the array **must be the length of the number of columns in the inventory**.
3. There is a reserved character `O` which is the character that represents an item that will be **filled by other view components** such as: pagination and the function `availableSlot(...)` from `onFirstRender`.

**Let's write a simple layout**

<img src="https://user-images.githubusercontent.com/24600258/224503337-f413ca61-231f-499d-b262-b6d5a1f683cb.png" alt="Preview" align="right">

```java
class LayeredView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(3).layout(
	     "         ",
	     " OOOOOOO ",
	     "         "
	);
    }

    @Override
    public void onFirstRender(RenderContext render) {
         render.availableSlot(new ItemStack(Material.GOLD_INGOT));
    }
}
```