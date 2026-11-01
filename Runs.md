# Runs

Runs are declared once in `multiloaderSettings { runs { } }` in the root project and created in
every loader project (`fabric`, `neoforge`, `forge`). The plugin only adds runs on its own for the
test mod and game tests (see [Testmod and Gametest](Testmod-and-Gametest)), so register
`client`/`server` yourself.

```kts
import net.morthen.gradle.multiloader.api.Loader

multiloaderSettings {
    runs {
        register("client") {
            client()
            displayName("Client")
            loadedMods.add(modId)
            jvmArg("-Dmixin.debug.export=true")
            maxHeapSize = "4G"
        }

        register("server") {
            server()
            loadedMods.add(modId)
            runDirectory("server")
        }

        // Fabric data generation, restricted to Fabric
        register("fabricData") {
            onlyOn(Loader.FABRIC)
            clientData {
                outputDirectory = layout.projectDirectory.dir("common/src/generated")
                strictValidation = true
            }
        }
    }
}
```

## Run types

Every run needs exactly one type. The last type function called wins.

| DSL                                 | Fabric                                           | NeoForge                                            | Forge              |
|-------------------------------------|--------------------------------------------------|-----------------------------------------------------|--------------------|
| `client()`                          | client                                           | `client`                                            | `client`           |
| `server()`                          | server (`nogui`)                                 | `server` + `nogui`                                  | `server` + `nogui` |
| `clientData { }` / `serverData { }` | client/server with Fabric API datagen properties | `clientData`/`serverData` (1.21.4+), `data` before  | `data`             |
| `gameTestServer()`                  | server with `fabric-api.gametest`                | `gameTestServer` with `neoforge.enableGameTest=true`| `gameTestServer`   |
| `type = RunType.CLIENT_GAMETEST`    | client with `fabric.client.gametest`             | not supported                                       | not supported      |

If a run type is not supported by a loader, the build fails with a message. Use `onlyOn(...)` to
restrict such runs to the loaders that support them. A run without a type fails as well.

## Run options

| Option                                    | Description                                                                 |
|-------------------------------------------|-----------------------------------------------------------------------------|
| `displayName("…")`                        | Name of the IDE run configuration (default: run name with a capital first letter). |
| `runDirectory("…")`                       | Directory under `runs/` (default: run name).                                |
| `sourceSetName`                           | Source set the run uses (default: `main`).                                  |
| `loadedMods`                              | Mod ids loaded by the run. **NeoForge only**, see [below](#loadedmods).     |
| `mainClass`                               | Overrides the main class.                                                   |
| `programArg(…)` / `programArgs(…)`        | Additional program arguments.                                               |
| `jvmArg(…)` / `jvmArgs(…)`                | Additional JVM arguments.                                                   |
| `systemProperty(key, value)`              | Additional system property.                                                 |
| `environment(key, value)`                 | Additional environment variable.                                            |
| `maxHeapSize`                             | Maximum heap size, e.g. `"4G"` (`-Xmx` on Fabric and NeoForge).             |
| `gui`                                     | `true` starts servers with their GUI (default: `false`, i.e. `nogui`).      |
| `onlyOn(Loader.FABRIC, …)`                | Creates the run only on the given loaders (default: all).                   |

### `loadedMods`

Only NeoForge reads `loadedMods`. Each entry must be the id of a mod registered in the project:
your `mod_id`, the test mod id or the game test mod id. The list **replaces** ModDevGradle's
default, so list every mod the run should load:

```kts
register("client") {
    client()
    loadedMods.add(modId)
}
```

If `loadedMods` is empty, the plugin logs an error and leaves ModDevGradle's default in place,
which loads every registered mod. Fabric and Forge ignore the setting.

## Added by the plugin

Besides your options, the plugin adds these to the runs:

| Loader   | Added                                                                                   |
|----------|-----------------------------------------------------------------------------------------|
| all      | `nogui` for server-side runs, unless `gui = true`                                       |
| Fabric   | system property `fabric-tag-conventions-v2.missingTagTranslationWarning=VERBOSE`        |
| NeoForge | system property `neoforge.enableGameTest=true` for `gameTestServer()` runs              |
| Forge    | `--mixin.config=<file>` for every config in the Forge project's `mixins`                |

## Data generation spec

Data runs (`clientData { }` / `serverData { }`) take a data generation spec. The mod to generate
data for is always your `mod_id`.

| Option              | Description                                                         |
|---------------------|---------------------------------------------------------------------|
| `outputDirectory`   | Output directory. **Required** for data runs.                       |
| `existingResources` | Existing resource directories (`--existing`). NeoForge/Forge only.  |
| `strictValidation`  | Strict validation of generated data. Fabric only.                   |

What the plugin passes to the game:

| Loader          | Arguments / system properties                                                                   |
|-----------------|-------------------------------------------------------------------------------------------------|
| Fabric          | `fabric-api.datagen`, `fabric-api.datagen.output-dir`, `fabric-api.datagen.modid`, optionally `fabric-api.datagen.strict-validation` |
| NeoForge, Forge | `--mod <mod_id> --all --output <outputDirectory>` and `--existing <dir>` per existing resource directory |

```kts
register("neoforgeData") {
    onlyOn(Loader.NEOFORGE)
    clientData {
        outputDirectory = layout.projectDirectory.dir("common/src/generated")
        existingResources.from(layout.projectDirectory.dir("common/src/main/resources"))
    }
}
```

For the usual multiloader setup you don't need a custom data run: the `datagen` project already
registers one that writes into `common/src/generated` (see [Project Types](Project-Types#loaderdatagen)).

## Gradle tasks

Each run becomes a Gradle task in every loader project it is created in:

| Loader   | Task name                                   | Example: run `client`  | Example: run `testmodClient` |
|----------|---------------------------------------------|------------------------|------------------------------|
| Fabric   | `run<Run name>`                             | `:fabric:runClient`    | `:fabric:runTestmodClient`   |
| NeoForge | `run<Run name>`                             | `:neoforge:runClient`  | `:neoforge:runTestmodClient` |
| Forge    | `run<Type>` on `main`, `run<Source set><Type>` otherwise | `:forge:runClient` | `:forge:runTestmodClient` |

On Forge the task name comes from the run **type** and the **source set**, not from the run name.
`<Type>` is `Client`, `Server`, `Data` or `GameTestServer`. That's also why Forge allows only one
run per type and source set. For example, the built-in `gameTests` run is `:forge:runGametestGameTestServer`
on Forge and `runGameTests` on Fabric and NeoForge. [Tasks](Tasks) lists all tasks.

## Run names

Run names become part of task names. ModDevGradle (NeoForge) only accepts names matching
`[a-zA-Z][\w-]*`, i.e. starting with a letter and containing only letters, digits, `_` and `-`.

## Run directories and IDE

- Runs use `<loader>/runs/<run directory>`. With `commonRunDirectory = true` all loaders share
  `common/runs/<run directory>`.
- Each run is registered as a Gradle run configuration in IntelliJ IDEA, named
  `<Project> <display name>`, e.g. `Fabric Client` or `Neoforge Testmod Client`. It appears after
  a Gradle sync. Loom's and ModDevGradle's own IDE run generation is turned off to avoid
  duplicates.
- From the command line, run the matching Gradle task, e.g. `./gradlew :fabric:runClient`.
