# Getting Started

## Requirements

- **Gradle 9** (the plugin repository builds with Gradle 9.8.1).
- **Java for Gradle itself:** the multiloader plugin, ModDevGradle and ForgeGradle need Java 17 or
  newer. Fabric Loom 1.19.3 is built for **Java 25**, so with a `fabric` project Gradle must run
  on Java 25. The Java version your mod is compiled with is set separately, see
  [Minecraft Versions](Minecraft-Versions).
- **Minecraft 1.20.1 or newer**, release versions only. Snapshots, pre-releases and release
  candidates are rejected.
- **The loader Gradle plugins** you use, declared in the root project with `apply false`
  (see [Root project](#root-project)). The multiloader plugin does not ship them.

| Plugin                       | Needed for                                        | Built against |
|------------------------------|---------------------------------------------------|---------------|
| `net.neoforged.moddev`       | **always** (`common`), plus `neoforge`, `datagen` | `2.0.148`     |
| `net.fabricmc.fabric-loom`   | `fabric`                                          | `1.19.3`      |
| `net.minecraftforge.gradle`  | `forge`                                           | `7.0.40`      |

`net.neoforged.moddev.legacyforge` and `net.fabricmc.fabric-loom-remap` come from the same
artifacts as the plugins above, so you don't declare them separately.

The [mod-publish-plugin](https://github.com/modmuss50/mod-publish-plugin) (`2.2.1`) used for
[Mod Publishing](Mod-Publishing) and IntelliJ's `idea-ext` plugin are dependencies of the
multiloader plugin. You don't declare them.

## Project layout

A typical project looks like this. Only `common` and at least one loader project are needed.

```
example-mod/
├── settings.gradle.kts
├── build.gradle.kts        ← applies the plugin, holds multiloaderSettings { }
├── gradle.properties       ← mod info and loader versions
├── CHANGELOG.md            ← optional, used as changelog by Mod Publishing
├── common/                 ← loader-independent code, compiled against vanilla
├── datagen/                ← optional, generates resources into common/src/generated
├── fabric/
├── forge/
└── neoforge/
```

The `common` project is called `common` by default. You can rename it with `commonProject`
(see [Configuration](Configuration)).

## `settings.gradle.kts`

```kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
        maven("https://maven.morthen.net/releases")
        maven("https://maven.neoforged.net/releases")
        maven("https://maven.minecraftforge.net")
        maven("https://maven.fabricmc.net")
    }
}

plugins {
    // Lets Gradle download the required JDK automatically
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}

rootProject.name = "example-mod"

include("common", "datagen", "fabric", "forge", "neoforge")
```

## `gradle.properties`

All mod and loader settings are read from here by default. Only list the loader versions you use.
[Properties and Environment](Properties-and-Environment) lists every property and who reads it.

```properties
group=com.example
version=1.0.0

# Minecraft (always required)
minecraft_version=26.1.2

# Mod info (all required)
mod_id=examplemod
mod_name=Example Mod
mod_author=You
mod_license=MIT
mod_description=An example mod.

# Loader versions
# common
neoform=26.1.2-1
# neoforge and datagen
neoforge=26.1.2.71
# forge
forge=64.1.0
# fabric
fabric_loader=0.19.3
fabric_api=0.155.2+26.1.2

# Optional: CurseForge / Modrinth projects, see "Mod Publishing"
#curseforge_id=123456
#modrinth_id=AbCdEfGh
```

> **Important:** `minecraft_version` must be set in `gradle.properties`. The plugin checks it as
> soon as it is applied, before any `multiloaderSettings { }` block runs.

## Root project

The plugin must be **applied** in the root project, not just added with `apply false`. That is
where the shared `multiloaderSettings { }` extension lives. The loader toolchains are only put on
the classpath with `apply false`. The plugin applies them to the right subprojects itself.

### `build.gradle.kts`

```kts
plugins {
    id("net.morthen.gradle.multiloader") version "0.2.0"

    id("net.neoforged.moddev") version "2.0.148" apply false        // always required
    id("net.fabricmc.fabric-loom") version "1.19.3" apply false     // if you have a fabric project
    id("net.minecraftforge.gradle") version "7.0.40" apply false    // if you have a forge project
}

multiloaderSettings {
    // Optional source sets, see "Testmod and Gametest"
    withTestmod()
    withGametest()

    // Runs are defined once and created in every loader project, see "Runs"
    runs {
        register("client") {
            client()
            displayName("Client")
            loadedMods.add(modId)
        }
        register("server") {
            server()
            displayName("Server")
            loadedMods.add(modId)
        }
    }

    // Files in which ${...} placeholders are replaced, see "Metadata Placeholders"
    applyMetadataReplacements(
        listOf("pack.mcmeta", "*.mixins.json", "fabric.mod.json", "META-INF/mods.toml", "META-INF/neoforge.mods.toml"),
        mapOf(
            "fabric_loader" to fabricLoaderVersion,
            "neoforge_version" to neoforgeVersion,
            "forge_version" to forgeVersion,
        )
    )
}
```

To upload releases to CurseForge and Modrinth, add a `withModPublish { }` block, see
[Mod Publishing](Mod-Publishing).

## Subprojects

Every subproject applies the plugin (without a version) and picks its `loader`.

### `common/build.gradle.kts`

Loader-independent code, compiled against vanilla Minecraft.

```kts
import net.morthen.gradle.multiloader.api.Loader

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.COMMON
}
```

### `datagen/build.gradle.kts`

Optional. Generates resources into `common/src/generated`
(see [Project Types](Project-Types#loaderdatagen)).

```kts
import net.morthen.gradle.multiloader.api.Loader

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.DATAGEN
}
```

### `fabric/build.gradle.kts`

`modifierType` is optional. It enables `<mod_id>.classtweaker` or `<mod_id>.accesswidener`
(see [Access Transformers and Wideners](Access-Transformers-and-Wideners)).

```kts
import net.morthen.gradle.multiloader.api.Loader
import net.morthen.gradle.multiloader.api.ModifierType

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.FABRIC
    modifierType = ModifierType.CLASS_TWEAKER   // optional, uses examplemod.classtweaker
}
```

### `neoforge/build.gradle.kts`

```kts
import net.morthen.gradle.multiloader.api.Loader

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.NEOFORGE
}
```

### `forge/build.gradle.kts`

`mixins` lists the mixin configs Forge should load. Fabric and NeoForge read them from their
metadata files instead.

```kts
import net.morthen.gradle.multiloader.api.Loader

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.FORGE
    mixins = listOf("examplemod.mixins.json", "examplemod.forge.mixins.json")
}
```

### Dependencies

Your own dependencies go into the `dependencies { }` block of each subproject. For mod
dependencies use the plugin's `multi*` configurations. They end up in `modImplementation` & co.
where Loom or ModDevGradle Legacy has to remap them, and in the plain configurations otherwise:

```kts
dependencies {
    multiImplementation("com.terraformersmc:modmenu:11.0.5")
}
```

The plugin already adds the repositories for CurseForge (`curse.maven`) and Modrinth
(`maven.modrinth`). [Dependencies](Dependencies) has all buckets and where they go.

## First steps

```sh
./gradlew :fabric:runClient       # start the Fabric client
./gradlew :datagen:runData        # generate data into common/src/generated
./gradlew build                   # build all jars
./gradlew publishToMavenLocal     # publish to ~/.m2
```

After a Gradle sync, IntelliJ IDEA shows a run configuration for every run, e.g. `Fabric Client`
or `Neoforge Server`. [Tasks](Tasks) lists all tasks.

**Next:** [Configuration](Configuration) lists every setting, [Project Types](Project-Types)
explains what the plugin sets up in each subproject.
