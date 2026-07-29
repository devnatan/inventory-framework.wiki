Welcome to the **Inventory Framework** documentation.

Looking for Gradle, version or something like that? Go to [Installation](Installation) page!

## Resources

* [Software Compatibility Table](#software-compatibility-table)
* [Versions Compatibility Table](#versions-compatibility-table)
* [About Third Party Libraries](#about-third-party-libraries)
* [Local Development](#local-development)
* [Help & Community](#help-&-community)

## Software Compatibility Table

| Software   | Minimum IF version | Status       |
|--------------|--------------------|--------------|
| Bukkit   | v1.x | ✅ Supported | 
| Paper   | v2.x | ✅ Supported | 
| Minestom | v3.3.0   | ✅ Supported |
| Folia | v3.5.0 | ✅ Supported |

## Versions Compatibility Table

Currently, we should support any Minecraft Server versions due to its compatibility with Bukkit.
If there's any issue with a different minecraft version, please report it in
[Issue Reporting](https://github.com/DevNatan/inventory-framework/issues) section.

Here is the compatibility table, see if your version is compatible before trying to use this library.\
(This table doesn't apply to [Protocol-Level Integrations](https://github.com/devnatan/inventory-framework/wiki/protocol-level-integrations))

| MC version     | Minimum IF version | Status       |
|----------------|--------------------|--------------|
| 1.8            | v1.x               | ✅ Supported |
| 1.9            | v2.4.x             | ✅ Supported |
| 1.10–1.18      | v2.5.x             | ✅ Supported |
| 1.19           | v2.5.4-rc.1        | ✅ Supported |
| 1.20           | v3.0.0-EAP         | ✅ Supported |
| 1.20.2         | v3.0.3             | ✅ Supported |
| 1.20.4         | v3.1.0-beta        | ✅ Supported |
| 1.21.x         | v3.2.0             | ✅ Supported |
| 1.21.5         | v3.3.0             | ✅ Supported |
| 1.21.7         | v3.4.0             | ✅ Supported |
| 1.21.8–1.21.10 | v3.5.5             | ✅ Supported |
| 26.x           | Unreleased         | ✅ Supported |

## About Third Party Libraries

IF uses third-party code to complement its functionality or to make its operation as complete and perfect as possible,
see the list of [third-party libraries](https://github.com/DevNatan/inventory-framework/blob/main/THIRDPARTY.md) and their licenses used in the project.

## Local Development

Minimum requirement is JDK 21 but Inventory Framework souce is written in Language Level 8! (`inventory-framework-platform-paper` alone requires JDK 25 to compile against Paper's 26.x API — Gradle's toolchain support will auto-provision it for you if it's not already installed.)

Install **Kotlin SDK** if you are going to develop in Kotlin source sets (available in all modules).

To get started, clone the project repository
```
git clone https://github.com/DevNatan/inventory-framework
```

Publish this to your local repository to use in your projects
```
./gradlew publishToMavenLocal
```

Create an executable plugin for all supported platforms
```
./gradlew shadowJar
```

Before creating a PR, check if everything is OK with lint, javadoc and build!\
Run `./gradlew lint` to format code and `./gradlew build` to run checks!
```
./gradlew lint build
```

## Help & Community

* [Issue Tracker](https://github.com/DevNatan/inventory-framework/issues)
* My personal Discord `rzvtnt` ([click to send friend request](https://discord.com/users/1275209324377145416))
* We are on [PaperMC Discord at #paper-dev](https://discord.com/invite/papermc) as well