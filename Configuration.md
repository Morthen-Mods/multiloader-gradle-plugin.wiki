# Configuration

The plugin has two extensions:

- `multiloaderSettings { }` in the **root project** holds everything shared by all subprojects.
- `multiloader { }` in each **subproject** picks the loader and a few loader-specific options.

## Root project: `multiloaderSettings { }`

Every property has a default, so the block may be empty. Most defaults are read from
`gradle.properties`; the table shows the property name.

| Property              | Type      | Default                          | Description                                                                 |
|-----------------------|-----------|----------------------------------|-----------------------------------------------------------------------------|
| `minecraftVersion`    | `String`  | `minecraft_version`              | Minecraft version used by all loaders.                                      |
| `javaVersion`         | `Int`     | derived from `minecraftVersion`  | Java toolchain for all subprojects (17, 21 or 25, see [Minecraft Versions](Minecraft-Versions)). |
| `commonProject`       | `String`  | `"common"`                       | Name of the common subproject.                                              |
| `commonRunDirectory`  | `Boolean` | `false`                          | `true` puts the run directories of all loaders into `common/runs/` instead of `<loader>/runs/`. |
| `modId`               | `String`  | `mod_id`                         | Mod id. Also used for jar and artifact names.                               |
| `modName`             | `String`  | `mod_name`                       | Display name (placeholder `mod_name`).                                      |
| `modAuthor`           | `String`  | `mod_author`                     | Author (placeholder `mod_author`).                                          |
| `modLicense`          | `String`  | `mod_license`                    | License (placeholder `mod_license`).                                        |
| `modDescription`      | `String`  | `mod_description`                | Description (placeholder `mod_description`).                                |
| `neoformVersion`      | `String`  | `neoform`                        | NeoForm version, used by `common` (1.20.2 and newer).                       |
| `neoforgeVersion`     | `String`  | `neoforge`                       | NeoForge version, used by `neoforge` and `datagen` (1.20.2 and newer).      |
| `forgeVersion`        | `String`  | `forge`                          | Forge version, used by `forge`.                                             |
| `fabricLoaderVersion` | `String`  | `fabric_loader`                  | Fabric Loader version, used by `fabric`.                                    |
| `fabricApiVersion`    | `String`  | `fabric_api`                     | Fabric API version, used by `fabric`.                                       |
| `runs`                | container | empty                            | Run definitions, see [Runs](Runs).                                          |

On Minecraft 1.20.1, `common` and `datagen` use ModDevGradle Legacy with the MCP version
`minecraft_version`, so `neoform` and `neoforge` are not read there.

| Function                                         | Description                                                     |
|--------------------------------------------------|-----------------------------------------------------------------|
| `withTestmod()` / `withTestmod { }`              | Adds the test mod source set and its runs, see [Testmod and Gametest](Testmod-and-Gametest). |
| `withGametest()` / `withGametest { }`            | Adds the game test source set and a game test server run.       |
| `applyMetadataReplacements(files, properties)`   | Replaces placeholders in matching resource files, see [Metadata Placeholders](Metadata-Placeholders). |
| `withModPublish { }`                             | Uploads releases to CurseForge and Modrinth, see [Mod Publishing](Mod-Publishing). |

Properties are set with the usual Kotlin DSL assignment:

```kts
multiloaderSettings {
    modId = "examplemod"
    commonRunDirectory = true
    javaVersion = 21
}
```

> **Important:** `minecraft_version` must always be present in `gradle.properties`, even if you
> set `minecraftVersion` here. The plugin validates the property as soon as it is applied.

> **Note:** `withTestmod` and `withGametest` read `modId` right away to build the default mod ids
> and runs. If you set `modId` in the block, set it **before** calling them.

## Subprojects: `multiloader { }`

| Property       | Type           | Default      | Description                                                                 |
|----------------|----------------|--------------|-----------------------------------------------------------------------------|
| `loader`       | `Loader`       | **required** | `Loader.COMMON`, `Loader.DATAGEN`, `Loader.FABRIC`, `Loader.FORGE` or `Loader.NEOFORGE`. |
| `modifierType` | `ModifierType` | not set      | **Fabric only.** `ModifierType.CLASS_TWEAKER` (`<mod_id>.classtweaker`) or `ModifierType.ACCESS_WIDENER` (`<mod_id>.accesswidener`). |
| `mixins`       | `List<String>` | empty        | **Forge only.** Mixin config files. They are passed to every Forge run as `--mixin.config=<file>` and written to the `MixinConfigs` attribute of the jar manifest. |

The subproject settings are read after the subproject's build script has been evaluated, so the
`multiloader { }` block can be anywhere in the script.

## Imports

The enums used in build scripts live in these packages and must be imported at the top of the
script:

| Type           | Import                                            | Used for                                   |
|----------------|---------------------------------------------------|--------------------------------------------|
| `Loader`       | `net.morthen.gradle.multiloader.api.Loader`       | `loader`, `onlyOn(...)`                    |
| `ModifierType` | `net.morthen.gradle.multiloader.api.ModifierType` | `modifierType`                             |
| `RunType`      | `net.morthen.gradle.multiloader.dsl.RunType`      | `type = RunType.CLIENT_GAMETEST`           |
| `ModSide`      | `net.morthen.gradle.multiloader.api.ModSide`      | `side` in [Mod Publishing](Mod-Publishing) |

The release types `STABLE`, `BETA` and `ALPHA` are available inside `withModPublish { }` without
an import.
