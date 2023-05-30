Navigation between screens is a built-in feature in Inventory Framework that allows you to move between screens in a simple way.

## Table of Contents

* [Basic Usage](#basic-usage)
* [Initial Data Transitivity](#initial-data-transitivty)
* [Navigation History](#navigation-history)

## Basic Usage

This example opens the `A` view when the player clicks in a item in the `B` view.

```java
class A extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        // Moves player to "B" view on click
        render.firstSlot(...).onClick(click -> click.open(B.class));
    }

}

class B extends View { ... }
```

It is possible to return to the previous screen using `.back()` the name of this is "Browsing History" as soon as a screen is opened from another this function will take the player back to the previous screen. 

```java
class A extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        // Moves player to "B" view on click
        render.firstSlot(...).onClick(click -> click.open(B.class));
    }

}

class B extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        // Moves player back to "A" view
        render.firstSlot(...).onClick(click -> click.back());
    }

}
```