
## Table of Contents

* Creating a Feature
* Implementation Instance
* Coding Conventions
  * [Naming Rules](#naming-rules)

1. Include the dependency on your project.
```java
dependencies {
    implementation 'me.devnatan:inventory-framework-anvil-input'
}
```

2. You can apply it so much locally that it's recommended if you need to control which frameworks can have this feature.\
```java
import static me.devnatan.inventoryframework.feature.AnvilInputFeature.AnvilInput;

viewFrame.install(AnvilInput);
```

## Coding Conventions
### Naming Rules

There are naming rules for features to make them easily identifiable, locatable and non-publicly extendable:

* PascalCase to the name of the constant that represents the [implementation instance](#implementation-instance) of this feature, e.g.: `MyAwesomeFeature`.
* Regarding the feature class rules:
  * Visibility must be `public final`;
  * Constructor *must be* `private` or *package-private*;
  * Cannot have any public fields unless they are effectively immutable;
  * Name *must be* suffixed with "Feature";
  * Be located inside the `me.devnatan.inventoryframework.feature` package, e.g.: "MyAwesomeFeature";
* [Implementation instance](#implementation-instance) constant of this feature *must be* `public`, `static` and `final`.

```java
public final MyAwesomeFeature implements Feature<...> {

    public static final Feature<...> MyAwesomeFeature = ...

    private MyAwesomeFeature() {}

    ...

}
```