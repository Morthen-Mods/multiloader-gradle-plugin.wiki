# Testmod and Gametest

`withTestmod()` and `withGametest()` add an extra source set to **every** subproject. The source
set:

- has access to the `main` source set,
- is registered as its own mod with Fabric and NeoForge,
- is **not** published (see [Maven Publishing](Maven-Publishing)).

Code shared between loaders goes into `common/src/testmod/…` or `common/src/gametest/…`.
Loader-specific code goes into `<loader>/src/testmod/…` or `<loader>/src/gametest/…`.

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

## Overview

| Helper           | Source set | Mod id              | Runs                                                        |
|------------------|------------|---------------------|-------------------------------------------------------------|
| `withTestmod()`  | `testmod`  | `<mod_id>_testmod`  | `testmodClient`, `testmodServer` (main mod + test mod)      |
| `withGametest()` | `gametest` | `<mod_id>_gametest` | `gameTests`, a game test server in `runs/server` (main mod + game test mod) |

The runs are normal runs and show up in the IDE like all others (see [Runs](Runs)).

The test mod and game test mod still need their own loader metadata (`fabric.mod.json`,
`neoforge.mods.toml`, `mods.toml`) in their source set's resources.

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
```
