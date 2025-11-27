Anvil Input allows the developer to process what the player wrote in an anvil's text field.

###### *Anvil Input is experimental and is not subject to the general compatibility guarantees given for the standard library: the behavior of such API may be changed or the API may be removed completely in any further release.*

## Versions Compatibility

| Server version   | Minimum IF version | Status            |
|------------------|--------------------|-------------------|
| 1.8–1.19         | v3.0.0             | ✅ Supported      |
| 1.20             | v3.0.0             | ✅ Supported      |
| 1.20.2           | v3.0.3             | ✅ Supported      |
| 1.20.4           | v3.1.0             | ✅ Supported      |
| 1.21.x           | v3.2.0             | ✅ Supported      |
| 1.21.4, 1.21.5   | v3.3.1             | ✅ Supported      |
| 1.21.6, 1.21.7   | v3.4.0             | ✅ Supported      |
| 1.21.8–1.21.10   | v3.5.5             | ✅ Supported      |

###### *Anvil Input is a [Protocol-Level Integration](Protocol-Level-Integrations) so its behavior is based on the current version and software of the server it is running on and may be inconsistent. See the Versions Compatibility table to know if it will work on your server.*

## Installation

Anvil Input is a external feature so you need to include it on your project build file

```groovy
implementation 'me.devnatan:inventory-framework-anvil-input:<version>'
```

And install it in your ViewFrame in order to be able to use it
```java
viewFrame.install(AnvilInputFeature.AnvilInput);
```

## Introduction

Anvil Input feature is often used for "searching something"-like views, it integrates very well with other features like [Context Flows](havigating-between-views#creating-flows-with-back-and-onresume) without having to write extra code for it.

Now you know everything!! Lets get started 🚀

## Getting Started

In your view, create a new `AnvilInput` instance to get started.

```java
final AnvilInput anvilInput = AnvilInput.createAnvilInput();
```

Then, apply it into your view configuration.\
Use `use(Modifier)` to apply Anvil Input as a configuration modifier.

<img width="348" alt="Preview" src="https://github.com/DevNatan/inventory-framework/assets/24600258/861d3d94-e933-4b34-a936-af750779fb74" align="right">

```java
@Override
public void onInit(ViewConfigBuilder config) {
    config.title("Hello world")
          .use(anvilInput); // <-- Look here
}
```

*...This document is still being written...*

## Technical Details

Here's some details that you may want to know about Anvil Input feature.

* Internally Anvil Input is a [State](state-management) value like [Pagination](https://github.com/DevNatan/inventory-framework/wiki/Pagination) so you access its value using `anvilInput.get(context)`;
* You need to apply Anvil Input state on your configuration because it's a Configuration Modifier;
* It's a [External Feature](installation#integration-with-external-features) so [installation in your ViewFrame](#installation) is needed to work;
* And then, it's a [Protocol-Level Integration](protocol-level-integrations) so its behavior may change depending on your game version or even be completely incompatible.