# Project Types

Each subproject sets `loader` in its `multiloader { }` block. This page describes what the plugin
sets up for each value.

## Root project

In the root project the plugin applies the same base plugins as in the subprojects (see below),
checks `minecraft_version` and creates the `multiloaderSettings { }` extension. It does not apply
a loader toolchain and has no publication.

The IntelliJ IDEA run configurations of all subprojects are registered here.

## All subprojects

Every subproject gets:

- the `java-library`, `maven-publish`, `version-catalog`, `idea` and `idea-ext` plugins,
- a Java toolchain set to `javaVersion`, plus sources and javadoc jars,
- version `<minecraft_version>-<version>` and archive name `<mod_id>-<project name>`,
  e.g. `examplemod-fabric-26.1.2-1.0.0.jar`,
- IntelliJ IDEA downloads of sources and javadoc,
- these repositories: Maven Central, `maven.morthen.net`, TerraformersMC, NeoForged, FabricMC,
  [CurseMaven](https://www.cursemaven.com) (only for group `curse.maven`) and the Modrinth Maven
  (only for group `maven.modrinth`),
- the `io.github.mcgradleconventions.loader` attribute (value: the loader, e.g. `fabric`) on its
  outgoing variants and its classpaths, so that dependencies resolve to the matching loader
  artifact,
- the `multiApi`, `multiImplementation`, `multiCompileOnly`, `multiCompileOnlyApi` and
  `multiRuntimeOnly` dependency configurations, connected to the plain or the `mod*`
  configurations of the loader toolchain (see [Dependencies](Dependencies)),
- the test mod and game test source sets, if enabled (see [Testmod and Gametest](Testmod-and-Gametest)),
- [metadata placeholders](Metadata-Placeholders) in all `processResources` tasks.

| Project    | [Maven publication](Maven-Publishing) | [Mod publishing](Mod-Publishing) | [Runs](Runs) from `runs { }` |
|------------|:-------------------------------------:|:--------------------------------:|:----------------------------:|
| `common`   | yes                                   | no                               | no                           |
| `datagen`  | no                                    | no                               | no (own `data` run)          |
| `fabric`   | yes                                   | yes                              | yes                          |
| `neoforge` | yes                                   | yes                              | yes                          |
| `forge`    | yes                                   | yes                              | yes                          |

## `Loader.COMMON`

- Compiles against vanilla Minecraft through ModDevGradle with `neoformVersion` (on 1.20.1:
  ModDevGradle Legacy with MCP).
- Adds `src/generated` as a resource directory. This is where the `datagen` project writes to.
- Applies `interface.json` for interface injection, if present (not on 1.20.1).
- Exposes its Java sources and resources to the other projects.

## Loader projects

`Loader.FABRIC`, `Loader.NEOFORGE`, `Loader.FORGE` and `Loader.DATAGEN` share this behaviour:

- They depend on `common` as `compileOnly`. Its Java sources are compiled into the project's jar
  and its resources are merged in. The javadoc and the sources jar include them too.
- The test mod and game test source sets also include `common/src/<source set>/java` and
  `common/src/<source set>/resources`.

`Loader.FABRIC`, `Loader.NEOFORGE` and `Loader.FORGE` additionally:

- create the runs from `multiloaderSettings { runs { } }`, see [Runs](Runs),
- get the [Mod Publishing](Mod-Publishing) configuration, if `withModPublish { }` is used.

### `Loader.FABRIC`

- Applies Fabric Loom: `fabric-loom-remap` with official Mojang mappings below Minecraft 26,
  `fabric-loom` from 26.1 on.
- Adds `minecraft`, `fabric-loader` and `fabric-api` (as `modImplementation` on obfuscated
  versions, `implementation` otherwise).
- Registers the mod, the test mod and the game test mod in Loom's `mods { }`.
- Applies the access widener or class tweaker set by `modifierType`.
- Sets `fabric-tag-conventions-v2.missingTagTranslationWarning=VERBOSE` on all runs.
- Turns off Loom's own IDE run generation. The plugin registers the IDE runs itself.
- Uploads the `remapJar` output below Minecraft 26 and the `jar` output from 26.1 on.

### `Loader.NEOFORGE`

- Applies ModDevGradle with `neoforgeVersion`. Not available for Minecraft 1.20.1.
- Registers the mod, test mod and game test mod.
- Applies `accesstransformer.cfg` and `interface.json`.
- Turns off ModDevGradle's own IDE run generation.

### `Loader.FORGE`

- Applies ForgeGradle 7 and adds `net.minecraftforge:forge:<minecraft_version>-<forgeVersion>`,
  together with the Forge repositories (Mavenizer, Forge Maven, Minecraft libraries).
- Applies `accesstransformer.cfg`.
- Passes the configs from `mixins` to every run as `--mixin.config=<file>` and writes them to the
  `MixinConfigs` attribute of the jar manifest.
- Moves the compiled classes and resources of each source set into
  `build/sourcesSets/<source set>`, so that both end up in one directory.
- Lets the test mod and game test source sets inherit the `implementation`, `compileOnly` and
  `runtimeOnly` dependencies of `main`.
- Forge allows only **one run per run type and source set**.
- With `withGametest()`, the game test server first runs data generation for the game test mod,
  see [Testmod and Gametest](Testmod-and-Gametest#forge).

## `Loader.DATAGEN`

- Applies ModDevGradle with `neoforgeVersion` (on 1.20.1: ModDevGradle Legacy with MCP) and the
  access transformer and interface injection files (interface injection not on 1.20.1).
- Registers your `mod_id` as a mod with ModDevGradle.
- Registers a `data` run (task `runData`, IDE configuration **Datagen Common Data**) that loads
  your mod. It writes to `common/src/generated` and reads existing resources from
  `common/src/main/resources`. The output is shared by all loaders. The run directory is
  `datagen/runs/data` (or `common/runs/data` with `commonRunDirectory`).
- The `data` run is built with the same run DSL as your own runs and handled like a NeoForge
  `clientData { }` run: it uses the `clientData` run type from Minecraft 1.21.4 on and `data`
  before (see [Runs](Runs#run-types)).
- The runs from `multiloaderSettings { runs { } }` are **not** created here.
- Is neither published to Maven nor uploaded to CurseForge or Modrinth.
