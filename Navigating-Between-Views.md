Navigation between screens is a built-in feature in IF that allows you to move between screens in a simple way.

## Table of Contents

* [Basic Usage](#basic-usage)
* [Initial Data Transitivity](#initial-data-transitivty)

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

## Initial Data Transitivity

Data transitivity during navigation between screens can simplify data resolution so that it is not necessary to re-declare each piece of data at each navigation.

In the ["Opening and Closing" in Basic Usage](Basic-Usage#opening-and-closing) or ["Initial State" in Advanced State Management](Advanced-State-Management) teaches you how to apply initial data when a view is opened, this data disappears when the view closes, however, you can keep it in case of transition from one screen to another.