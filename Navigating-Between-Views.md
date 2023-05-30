## Table of Contents

* [Basic Usage](#basic-usage)
* [Initial Data Transitivity](#initial-data-transitivty)
* [Navigation History](#navigation-history)

## Basic Usage

This example opens the `A` view when the player clicks in a item in the `B` view.

```java
class A extends View { ... }

class B extends View {

    @Override
    public void onFirstRender(RenderContext render) {
        render.firstSlot(...).onClick(click -> click.open(A.class));
    }

}
```