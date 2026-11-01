# Testmod and Gametest

`withTestmod()` and `withGametest()` add an extra source set to **every** subproject. The source
set:

- has access to the `main` source set (its output and classpaths),
- is registered as its own mod with Fabric and NeoForge,
- is **not** published (see [Maven Publishing](Maven-Publishing)).

Code shared between loaders goes into `common/src/testmod/…` or `common/src/gametest/…`.
Loader-specific code goes into `<loader>/src/testmod/…` or `<loader>/src/gametest/…`. The loader
projects compile the shared code together with their own, just like for `main`.

## Configuration

Both helpers can be called without arguments or with a configuration block:

```kts
multiloaderSettings {
    withTestmod {
        modId = "examplemod_testmod"   // default: <mod_id>_testmod
        sourceSet = "testmod"          // default: testmod
        clientRun = true               // default: true, run "testmodClient"
        serverRun = false              // default: true, run "testmodServer"
    }

    withGametest {
        modId = "examplemod_gametest"  // default: <mod_id>_gametest
        sourceSet = "gametest"         // default: gametest
    }
}
```

- `clientRun` and `serverRun` only affect `withTestmod`. `withGametest` always creates its game
  test server run.
- The default mod ids are built from `modId` when the helper is called. If you set `modId` in
  `multiloaderSettings { }`, do it before calling the helpers.

## Overview

| Helper           | Source set | Mod id              | Runs                                                        |
|------------------|------------|---------------------|-------------------------------------------------------------|
| `withTestmod()`  | `testmod`  | `<mod_id>_testmod`  | `testmodClient` (*Testmod Client*), `testmodServer` (*Testmod Server*), both loading the main mod and the test mod |
| `withGametest()` | `gametest` | `<mod_id>_gametest` | `gameTests` (*Gametest Server*), a game test server in `runs/server`, loading the main mod and the game test mod |

The run names use the source set name, e.g. `mytestsClient` for `sourceSet = "mytests"`. The runs
are normal runs and show up in the IDE like all others (see [Runs](Runs)).

| Run             | Fabric                      | NeoForge                    | Forge                                 |
|-----------------|-----------------------------|-----------------------------|---------------------------------------|
| `testmodClient` | `:fabric:runTestmodClient`  | `:neoforge:runTestmodClient`| `:forge:runTestmodClient`             |
| `testmodServer` | `:fabric:runTestmodServer`  | `:neoforge:runTestmodServer`| `:forge:runTestmodServer`             |
| `gameTests`     | `:fabric:runGameTests`      | `:neoforge:runGameTests`    | `:forge:runGametestGameTestServer`    |

The test mod and game test mod still need their own loader metadata (`fabric.mod.json`,
`neoforge.mods.toml`, `mods.toml`) in their source set's resources.

## Forge

On Forge the plugin does a bit more:

- The test mod and game test source sets inherit the `implementation`, `compileOnly` and
  `runtimeOnly` dependencies of `main`.
- With `withGametest()`, the game test server needs its test data before it starts. The plugin
  registers a data run for the game test mod (`runGametestData`, `--mod <game test mod id> --all`,
  plus `--mixin.config=<file>` for every config in `mixins`) that writes to
  `build/generated/gametestData`, copies the result into the game test resources
  (`copyGametestGeneratedData`) and makes `runGametestGameTestServer` depend on it. So
  `./gradlew :forge:runGametestGameTestServer` generates the data and starts the server in one go.

## Example layout

```
common/src/
├── main/
├── testmod/
│   ├── java/…
│   └── resources/
└── gametest/
    ├── java/…
    └── resources/
fabric/src/
├── main/
├── testmod/resources/fabric.mod.json
└── gametest/resources/fabric.mod.json
neoforge/src/
├── main/
├── testmod/resources/META-INF/neoforge.mods.toml
└── gametest/resources/META-INF/neoforge.mods.toml
forge/src/
├── main/
├── testmod/resources/META-INF/mods.toml
└── gametest/resources/META-INF/mods.toml
```
