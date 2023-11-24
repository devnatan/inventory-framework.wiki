Anvil Input is a feature that allows you to process what the player wrote in an anvil's text field.

* [Installation](#installation)
* [Versions Compatibility](#versions-compatibility)
* [Introduction](#introduction)
* [Getting Stated](#getting-started)
  * Input Retrieval and Update
  * Local Configuration
  * Handling Input Change
  * Global Configuration
* Creating a "Search something" with Anvil Input
* [Technical Details](#technical-details)

###### *Anvil Input is experimental and is not subject to the general compatibility guarantees given for the standard library: the behavior of such API may be changed or the API may be removed completely in any further release.*

## Installation

Anvil Input is a external feature so you need to include it on your project build file and install it in your ViewFrame in order to be able to use it.

```groovy
// build.gradle
implementation 'me.devnatan:inventory-framework-anvil-input:3.0.0'
```
```java
import me.devnatan.inventoryframework.AnvilInputFeature.AnvilInput;

viewFrame.install(AnvilInput);
```

## Versions Compatibility

| Server version   | Minimum IF version | Status            |
|------------------|--------------------|-------------------|
| 1.8-1.19         |                    | ⚠️ Not tested     |
| 1.20             | v3.0.0             | ✅ Supported      |
| 1.20.2           | v3.0.3             | ✅ Supported      |

###### *Anvil Input is a [Protocol-Level Integration](Protocol-Level-Integrations) so its behavior is based on the current version and software of the server it is running on and may be inconsistent. See the Versions Compatibility table to know if it will work on your server.*

## Introduction

Anvil Input feature is often used for "searching something", it integrates very well with other feature and having it implemented in the Inventory Framework ecosystem is incredible because you can integrate it with cool things like [Context Flows](havigating-between-views#creating-flows-with-back-and-onresume) without having to write extra code for it.



Now you know everything!! Lets get started 🚀

## Getting Started

In your view, create a new `AnvilInput` instance to get started.

```java
private final AnvilInput anvilInput = AnvilInput.createAnvilInput();
```

Then, apply it into your view configuration. Use `use(Modifier)` to apply Anvil Input as a configuration modifier.

<img width="348" alt="Preview" src="https://github.com/DevNatan/inventory-framework/assets/24600258/861d3d94-e933-4b34-a936-af750779fb74" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.use(anvilInput) // <-- Look here
          .title("Hello world");
}
```

> **Note:** Using `type(ViewType.ANVIL)` is not needed, view type is automatically set by Anvil Input feature.

*...This document is still being written...*

## Technical Details

Here's some details that you may want to know about Anvil Input feature.

* Internally Anvil Input is a [State](state-management) value like [Pagination](https://github.com/DevNatan/inventory-framework/wiki/Pagination) so you access its value using `anvilInput.get(context)`;
* You need to apply Anvil Input state on your configuration because it's a Configuration Modifier;
* It's a [External Feature](installation#integration-with-external-features) so [installation in your ViewFrame](#installation) is needed to work;
* And then, it's a [Protocol-Level Integration](protocol-level-integrations) so its behavior may change depending on your game version or even be completely incompatible.