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
            maxHeapSize.set("4G")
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
                modId = "examplemod"
                outputDirectory = layout.projectDirectory.dir("common/src/generated")
                strictValidation = true
            }
        }
    }
}
```

## Run types

| DSL                                 | Fabric                                           | NeoForge                                            | Forge              |
|-------------------------------------|--------------------------------------------------|-----------------------------------------------------|--------------------|
| `client()`                          | client                                           | `client`                                            | `client`           |
| `server()`                          | server (`nogui`)                                 | `server` + `nogui`                                  | `server` + `nogui` |
| `clientData { }` / `serverData { }` | client/server with Fabric API datagen properties | `clientData`/`serverData` (1.21.4+), `data` before  | `data`             |
| `gameTestServer()`                  | server with `fabric-api.gametest`                | `gameTestServer` with `neoforge.enableGameTest`     | `gameTestServer`   |
| `type = RunType.CLIENT_GAMETEST`    | client with `fabric.client.gametest`             | not supported                                       | not supported      |

If a run type is not supported by a loader, the build fails with a message. Use `onlyOn(...)` to
restrict such runs to the loaders that support them.

## Run options

| Option                                    | Description                                                                 |
|-------------------------------------------|-----------------------------------------------------------------------------|
| `displayName("…")`                        | Name of the IDE run configuration (default: run name).                      |
| `runDirectory("…")`                       | Directory under `runs/` (default: run name).                                |
| `sourceSetName`                           | Source set the run uses (default: `main`).                                  |
| `loadedMods`                              | Mod ids loaded by the run. Used by NeoForge, where it replaces the default, so list every mod the run should load. |
| `mainClass`                               | Overrides the main class.                                                   |
| `programArg(…)` / `programArgs(…)`        | Additional program arguments.                                               |
| `jvmArg(…)` / `jvmArgs(…)`                | Additional JVM arguments.                                                   |
| `systemProperty(key, value)`              | Additional system property.                                                 |
| `environment(key, value)`                 | Additional environment variable.                                            |
| `maxHeapSize`                             | Maximum heap size, e.g. `"4G"`.                                             |
| `gui`                                     | `true` starts servers with their GUI (default: `false`, i.e. `nogui`).      |
| `onlyOn(Loader.FABRIC, …)`                | Creates the run only on the given loaders (default: all).                   |

## Data generation spec

Data runs (`clientData { }` / `serverData { }`) take a data generation spec:

| Option              | Description                                                         |
|---------------------|---------------------------------------------------------------------|
| `modId`             | Mod to generate data for. Set it explicitly.                        |
| `outputDirectory`   | Output directory. Set it explicitly.                                |
| `existingResources` | Existing resource directories (`--existing`). NeoForge/Forge only.  |
| `strictValidation`  | Strict validation of generated data. Fabric only.                   |

For the usual multiloader setup you don't need a custom data run: the `datagen` project already
registers one that writes into `common/src/generated` (see [Project Types](Project-Types)).

## Run directories and IDE

- Runs use `<loader>/runs/<run directory>`. With `commonRunDirectory = true` all loaders share
  `common/runs/<run directory>`.
- Each run is registered as a Gradle run configuration in IntelliJ IDEA, named
  `<Project> <display name>`, e.g. `Fabric Client` or `Neoforge Testmod Client`. Loom's and
  ModDevGradle's own IDE run generation is turned off to avoid duplicates.
- From the command line, run the matching Gradle task, e.g. `./gradlew :fabric:runClient`.
