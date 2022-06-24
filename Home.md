Welcome to the inventory-framework wiki!

**IF** (**I**nventory **F**ramework) is a Bukkit Inventory API framework that allows you to create custom inventories
with varied interaction treatments that would be almost impossible to create manually by the developer.

We provide to you with extra inventory manipulation functionality, common code for creating inventories of different types, 
resolution and detection of known platform issues that are resolved internally, high-level secure and robust API.

## Resources
* [Releases](https://github.com/DevNatan/inventory-framework/releases)
* [Examples](https://github.com/DevNatan/inventory-framework/tree/main/examples)

## Help & Community
* [Issue Track](https://github.com/DevNatan/inventory-framework)
* [Discord](https://discord.gg/pAz7HTSwEp)

## Installing
See installation instructions on [readme](https://github.com/DevNatan/inventory-framework#installing).

## Supported Environments
This project initially developed only for version MC 1.8.8, but over time support for newer
versions has been added.

Currently, we should support any Minecraft Server versions due to its compatibility with Bukkit.
If there's any issue with a different minecraft version, please report it in
[Issue Reporting](https://github.com/DevNatan/inventory-framework/issues) section.

Here is the compatibility table, see if your version is compatible before trying to use the library.

| MC version | Minimum IF version | Status        |
|------------|--------------------|---------------|
| 1.8        | v1.0               | ✅ Supported   |
| 1.9–1.15   |                    | ⚠️ Not tested |
| 1.16       | v2.3               | ✅ Supported   |
| 1.17       | v2.3.2             | ✅ Supported   |
| 1.18       | v2.3.2             | ✅ Supported   |

## Local Development
###### Requirements
* JDK 8
* Kotlin SDK *(optional)*

Clone the project repository
```
git clone https://github.com/DevNatan/inventory-framework
```

Build it using
```
./gradlew build
```

Create an executable plugin for Bukkit
```
./gradlew shadowJar
```