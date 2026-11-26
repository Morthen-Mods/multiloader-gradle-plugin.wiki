# Multiloader Gradle Plugin

A Gradle plugin that sets up Minecraft multiloader mod projects. You write your mod once in a
`common` project and ship it for **Fabric**, **NeoForge** and **Forge**. The plugin applies and
configures the loader toolchains, wires the common code into every loader, and adds runs, test
source sets, metadata placeholders, Maven publishing and uploads to CurseForge and Modrinth.

> **Important – Credits:** This plugin is inspired by [UpCraft](https://github.com/Up-Mods)'s
> [Multiloader Plugin](https://github.com/Up-Mods/multiloader-gradle-plugin) and contains parts
> of its code.

## Pages

**Setup**

| Page                                | Content                                                                        |
|-------------------------------------|--------------------------------------------------------------------------------|
| [Getting Started](Getting-Started)  | Requirements, project layout and a complete setup                              |
| [Configuration](Configuration)      | All settings of `multiloaderSettings { }` and `multiloader { }`                |
| [Project Types](Project-Types)      | What the plugin does in `common`, `datagen`, `fabric`, `neoforge` and `forge`  |

**Features**

| Page                                                                 | Content                                                                    |
|----------------------------------------------------------------------|----------------------------------------------------------------------------|
| [Dependencies](Dependencies)                                         | The `multi*` dependency configurations and where they end up per loader    |
| [Runs](Runs)                                                         | The shared run DSL, run types, run options and the Gradle tasks it creates |
| [Testmod and Gametest](Testmod-and-Gametest)                         | Extra source sets for a test mod and game tests                            |
| [Metadata Placeholders](Metadata-Placeholders)                       | `${mod_id}`, `${version}` & co. in `fabric.mod.json`, `mods.toml`, …       |
| [Access Transformers and Wideners](Access-Transformers-and-Wideners) | Access transformers, access wideners, class tweakers and interface injection |
| [Maven Publishing](Maven-Publishing)                                 | Maven publications and repository configuration                            |
| [Mod Publishing](Mod-Publishing)                                     | Uploading releases to CurseForge and Modrinth                              |

**Reference**

| Page                                                         | Content                                                         |
|--------------------------------------------------------------|-----------------------------------------------------------------|
| [Minecraft Versions](Minecraft-Versions)                     | Supported versions and what changes between them                |
| [Properties and Environment](Properties-and-Environment)     | Every `gradle.properties` entry and environment variable read   |
| [Tasks](Tasks)                                               | The Gradle tasks you will use, per project                      |
| [Troubleshooting](Troubleshooting)                           | Error messages of the plugin and what to do about them          |

## Features at a glance

- **One plugin for every subproject.** A single `loader` setting turns a subproject into the
  `common`, `datagen`, `fabric`, `forge` or `neoforge` project.
- **Shared settings in one place.** Mod info, loader versions, runs, replacements and publishing
  are configured once in the root project and read from `gradle.properties` by default.
- **Common code included automatically.** The loader projects compile against `common` and
  bundle its sources and resources into their own jar, sources jar and javadoc.
- **One run DSL for all loaders.** Define `client`, `server`, data or game test runs once. They
  are translated to Fabric Loom, ModDevGradle or ForgeGradle and registered as IntelliJ IDEA
  run configurations.
- **Test mod and game test source sets** with their own mod ids and ready-made runs.
- **Metadata placeholders** in `fabric.mod.json`, `neoforge.mods.toml`, `mods.toml`,
  `pack.mcmeta`, mixin configs and so on.
- **Access transformers, access wideners/class tweakers and interface injection** are picked up
  from `common` or from the loader project.
- **Data generation** into `common/src/generated`, shared by all loaders.
- **Maven publishing** for `common` and every loader project, with the repository configured
  through environment variables.
- **Mod publishing** to CurseForge and Modrinth for every loader project, with shared release
  settings and dependencies, based on [mod-publish-plugin](https://github.com/modmuss50/mod-publish-plugin).
- **Version-aware.** Java version, obfuscated vs. unobfuscated Minecraft, and legacy (1.20.1)
  vs. modern toolchains are picked from the Minecraft version.
