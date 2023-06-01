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
implementation 'me.devnatan:inventory-framework-programatic-title-update'
```

## Usage

This example uses [Advanced State Management](Advanced-State-Management) and [Scheduled Updates](Scheduled-Updates) feature.

```java
private final MutableIntState counter = mutableIntState();

@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Title").scheduleUpdate(10L);
}

@Override
public void onUpdate(UpdateContext update) {
    update.updateTitle("Title: " + counter.increment(update));

```


## Limitations

TBD

## Versions Compatibility

TBD