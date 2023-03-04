Creating views in the Inventory Framework is pretty simple, but of course there are more advanced things to be learned over time. On this page you will learn only the basic functionality of a view.

Let's get started and create a simple view, just create a regular class and extend the `View` class.

<img src="https://user-images.githubusercontent.com/24600258/222913337-bad0e64e-f6f5-4d60-bdc3-7347f44cc8a6.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {
}
```

###### *When there is no explicitly defined configuration for your view, IF creates an inventory using the current platform standards (Bukkit, Sponge, etc)*

Configuration is done through the `onInit(ViewConfigBuilder config)` function, override this function to configure your view.

<img src="https://user-images.githubusercontent.com/24600258/222913542-cb48a56b-3e99-452a-b6f9-800e3be34cfa.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.size(5);
    }

}
```

<img src="https://user-images.githubusercontent.com/24600258/222914049-7505435d-26f1-4853-8616-308457accadf.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.title("Octopus");
    }

}
```

IF supports several types of inventory, it is also possible to change them in the configuration.

<img src="https://user-images.githubusercontent.com/24600258/222915151-be5dcc80-f668-415e-b77b-e1912a9d1558.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.type(ViewType.HOPPER);
    }

}
```

<br/>

It is possible to conditionally configure inventory title, size and type via the `onOpen` function, which is called before the inventory is displayed or created for a player.

<img src="https://user-images.githubusercontent.com/24600258/222914518-585be02a-97c3-4a13-9529-57ad94bb5ecf.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onOpen(OpenContext open) {
        open.setTitle("Hi, " + ctx.getPlayer().getName() + "!");
    }

}
```

You can also inherit pre-made configurations from other places to reuse them in your view.

```java
static final ViewConfig defaultConfig = ViewConfigBuilder.create()
    .title("Default title")
    .cancelOnClick();
```

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.inheritFrom(defaultConfig);
    }

}
```

## Adding items

To add items to the inventory, override the `onFirstRender` function and use the methods suffixed with `slot`.

Item definition functions return a constructor used for [handling interactions](Interaction-Handling) and other things.

<img src="https://user-images.githubusercontent.com/24600258/222915384-8ec018d3-78e2-4f96-a6b5-b2869b719995.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.slot(4, new ItemStack(Material.EGG));
    }

}
```

It is also possible to define the position of the item based on row and column.

<img src="https://user-images.githubusercontent.com/24600258/222915581-81475a4f-99ef-45e8-be13-be95cae4981b.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.slot(2, 5, new ItemStack(Material.EGG));
    }

}
```

In case you need to add an item to the first or last slot of the inventory, using the `firstSlot` and `lastSlot`.

<img src="https://user-images.githubusercontent.com/24600258/222915740-ea2e2d68-7cc2-434c-a17b-a0183f086aa2.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.firstSlot(new ItemStack(Material.EGG));
	render.lastSlot(new ItemStack(Material.EGG));
    }

}
```

Using these functions is **highly recommended** as this function is **based on the container's settings** and is **self-adaptive**, i.e. if you change the type or size of the container or have a conditionally defined size this function **will always set the item in the right place**.

<img src="https://user-images.githubusercontent.com/24600258/222915811-a7ecfec5-600d-4a0d-8d88-cc0364aef8a7.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.type(ViewType.HOPPER);
    }

    @Override
    public void onFirstRender(RenderContext render) {
        render.firstSlot(new ItemStack(Material.EGG));
	render.lastSlot(new ItemStack(Material.EGG));
    }

}
```

Through the `availableSlot` function you can resemble the behavior of the `Inventory.addItem` of Bukkit that sets the item in the next available slot of the inventory.

But, this function does more than just that, it adapts to your view conditions, for example: if you have a layout it sets the item in the next available slot in the layout, now, if you have pagination it sets the item in the next available slot respecting paging limits.

<img src="https://user-images.githubusercontent.com/24600258/222916124-03344bb2-10a0-4c0e-b8ec-c595d07342f4.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.firstSlot(new ItemStack(Material.EGG));
        render.availableSlot(new ItemStack(Material.DIAMOND));
    }

}
```

It is especially useful in cases where there is a series of data to be iterated and defined items from this data.

<img src="https://user-images.githubusercontent.com/24600258/222916309-c3ed8e20-5d94-415c-bd47-b4083a86d2f8.png" alt="Preview" align="right">

```java
import me.devnatan.inventoryframework.View;

class CoolView extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.slot(1, new ItemStack(Material.EGG)); // will not be ignored in the iteration below

        for (int i = 1; i <= 5; i++) {
            render.availableSlot(new ItemStack(Material.DIAMOND, i));
    }

}
```

## Next Topics
See also about [Interaction Handling](Interaction-Handling) to handle player clicks and [Registration, Open and Close](Registration,-Open-and-Close) to display a view to a player.