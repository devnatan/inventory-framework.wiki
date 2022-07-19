Welcome to the inventory-framework wiki!

**IF** (**I**nventory **F**ramework) is a Bukkit Inventory API framework that allows you to create custom inventories
with varied interaction treatments that would be almost impossible to create manually by the developer.

We provide to you with extra inventory manipulation functionality, common code for creating inventories of different types, 
resolution and detection of known platform issues that are resolved internally, high-level secure and robust API.

## Resources
* [Installation](https://github.com/DevNatan/inventory-framework/wiki/Installation)
* [Releases](https://github.com/DevNatan/inventory-framework/releases)
* [Examples](https://github.com/DevNatan/inventory-framework/tree/main/examples)

## Help & Community
* [Issue Track](https://github.com/DevNatan/inventory-framework)
* [Discord](https://discord.gg/pAz7HTSwEp)

## Versions Compatibility
This project initially developed only for version MC 1.8.8, but over time support for newer
versions has been added.

Currently, we should support any Minecraft Server versions due to its compatibility with Bukkit.
If there's any issue with a different minecraft version, please report it in
[Issue Reporting](https://github.com/DevNatan/inventory-framework/issues) section.

Here is the compatibility table, see if your version is compatible before trying to use the library.

| MC version | Minimum IF version | Status         |
|------------|--------------------|----------------|
| 1.8        | v1.0               | ✅ Supported  |
| 1.9        | v2.4.0             | ✅ Supported  |
| 1.9–1.15   |                    | ⚠️ Not tested |
| 1.16       | v2.3               | ✅ Supported  |
| 1.17       | v2.3.2             | ✅ Supported  |
| 1.18       | v2.3.2             | ✅ Supported  |
| 1.19       | v2.4.0             | ✅ Supported  |

## Third-Party
IF uses third-party code to complement its functionality or to make its operation as complete and perfect as possible,
see the list of [third-party libraries](https://github.com/DevNatan/inventory-framework/blob/main/THIRDPARTY.md) and their licenses used in the project.

## Local Development
You will need to have **Java Development Kit (JDK) v1.8**
and/or **Kotlin SDK** if you are going to develop in the Kotlin module.

Clone the project repository
```
git clone https://github.com/DevNatan/inventory-framework
```

Run code format checks and see if the tests are passing
```
./gradlew check
```

Publish this to your local repository to use in your projects
```
./gradlew publishToMavenLocal
```

Create an executable plugin for all supported platforms
```
./gradlew shadowJar
```