Anvil Input feature is not available yet.

###### *Anvil Input is experimental and is not subject to the general compatibility guarantees given for the standard library: the behavior of such API may be changed or the API may be removed completely in any further release.*

## Versions Compatibility

###### *Anvil Input is a [Protocol-Level Integration](Protocol-Level-Integrations) so its behavior is based on the current version and software of the server it is running on and may be inconsistent. See the Versions Compatibility table to know if it will work on your server.*

| Server version   | Minimum IF version | Status            |
|------------------|--------------------|-------------------|
| 1.8-1.19         |                    | ⚠️ Not tested     |
| 1.20             | v3.0.0             | ✅ Supported      |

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

## Usage

```java
class MyAwesomeInput extends View {

    private final AnvilInput anvilInput = AnvilInput.createAnvilInput();

    @Override
    public void onInit(ViewConfigBuilder config) {
        config.type(ViewType.ANVIL).with(anvilInput);
    }
}
```