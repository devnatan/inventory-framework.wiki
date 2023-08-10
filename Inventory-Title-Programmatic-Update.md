This feature is not available yet.

---

The programmatic update of the inventory title feature allows the developer to update the title of the current inventory being displayed to the player to be changed without requiring an immediate close and reopen of it.

###### *Inventory Title Programmatic Update is a [Feature (for developers)](Features-System) and [Protocol-Level Integration](Protocol-Level-Integrations) so its behavior is based on the current version and software of the server it is running on and may be inconsistent.*

## Table of Contents

* [Project Setup](#project-setup)
* [Usage](#usage)
* [Limitations](#limitations)
* [Versions Compatibility](#versions-compatibility)

## Project Setup

Inventory Title Programmatic Update is available under the `inventory-framework-programmatic-title-update` artifact.\
See the [Integration with External Features](https://github.com/DevNatan/inventory-framework/wiki/Installation#integration-with-external-features) documentation if you don't know yet how to install a feature.

```kotlin
implementation 'me.devnatan:inventory-framework-programatic-title-update:<version>'
```

## Usage

This examples creates a counter [state](Advanced-State-Management) with initial value of `0` and [schedules the view to update](Scheduled-Updates) every `20` ticks (1 second) and on each update increments the counter state by `1`.

```java
private final MutableIntState counter = mutableIntState(0);

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Initial title")
          .scheduleUpdate(20L);
}

@Override
public void onUpdate(UpdateContext update) {
    update.updateTitleForEveryone("Updated title: " + counter.increment(update));
}
```


## Limitations

TBD

## Versions Compatibility

| Server version   | Minimum IF version | Status           |
|------------------|--------------------|------------------|
| 1.8              | v1.0               | ✅ Supported    |
| 1.9-1.16         | v2.4.0             | ✅ Supported    |
| 1.17–1.18        |                    | ⚠️ Not tested   |
| 1.19             |                    | ⚠️ Not tested   |
| 1.20             |                    | ⚠️ Not tested   |