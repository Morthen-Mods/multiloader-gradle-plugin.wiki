# Project Types

Each subproject sets `loader` in its `multiloader { }` block. This page describes what the plugin
sets up for each value.

## All subprojects

Every subproject gets:

- the `java-library`, `maven-publish`, `idea` and `idea-ext` plugins,
- a Java toolchain set to `javaVersion`, plus sources and javadoc jars,
- version `<minecraft_version>-<version>` and archive name `<mod_id>-<project name>`,
  e.g. `examplemod-fabric-26.1.2-1.0.0.jar`,
- IntelliJ IDEA downloads of sources and javadoc,
- these repositories: Maven Central, `maven.morthen.net`, TerraformersMC, NeoForged, FabricMC,
  [CurseMaven](https://www.cursemaven.com) (group `curse.maven`) and the Modrinth Maven
  (group `maven.modrinth`),
- the `io.github.mcgradleconventions.loader` attribute on its variants and classpaths, so that
  dependencies resolve to the matching loader artifact,
- a Maven publication, see [Maven Publishing](Maven-Publishing).

## `Loader.COMMON`

- Compiles against vanilla Minecraft through ModDevGradle with `neoformVersion` (on 1.20.1:
  ModDevGradle Legacy with MCP).
- Adds `src/generated` as a resource directory. This is where the `datagen` project writes to.
- Applies `interface.json` for interface injection, if present.
- Exposes its Java sources and resources to the loader projects.

## Loader projects

`Loader.FABRIC`, `Loader.NEOFORGE` and `Loader.FORGE` share this behaviour:

- They depend on `common` as `compileOnly`. Its Java sources are compiled into the loader's jar
  and its resources are merged in. The javadoc and the sources jar include them too.
- The test mod and game test source sets also include `common/src/<source set>/java` and
  `common/src/<source set>/resources`.
- The runs from `multiloaderSettings { runs { } }` are created, see [Runs](Runs).

### `Loader.FABRIC`

- Applies Fabric Loom: `fabric-loom-remap` with official Mojang mappings below Minecraft 26,
  `fabric-loom` from 26.1 on.
- Adds `minecraft`, `fabric-loader` and `fabric-api` (as `modImplementation` on obfuscated
  versions, `implementation` otherwise).
- Registers the mod, the test mod and the game test mod in Loom's `mods { }`.
- Applies the access widener or class tweaker set by `modifierType`.
- Sets `fabric-tag-conventions-v2.missingTagTranslationWarning=VERBOSE` on all runs.

### `Loader.NEOFORGE`

- Applies ModDevGradle with `neoforgeVersion`. Not available for Minecraft 1.20.1.
- Registers the mod, test mod and game test mod.
- Applies `accesstransformer.cfg` and `interface.json`.

### `Loader.FORGE`

- Applies ForgeGradle 7 and adds `net.minecraftforge:forge:<minecraft_version>-<forgeVersion>`,
  together with the Forge repositories.
- Applies `accesstransformer.cfg` and registers the configs listed in `mixins`.
- Forge allows only **one run per run type and source set**.

## `Loader.DATAGEN`

- Applies ModDevGradle (on 1.20.1: ModDevGradle Legacy) and the access transformer / interface
  injection files.
- Registers a `data` run (`runData`, IDE configuration **Common Datagen**) for your `mod_id`. It
  writes to `common/src/generated` and reads existing resources from `common/src/main/resources`.
  The output is shared by all loaders.
