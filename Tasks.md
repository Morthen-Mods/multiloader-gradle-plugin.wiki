# Tasks

The Gradle tasks you will use most. Run a task in one project with `./gradlew :<project>:<task>`,
or in the root project with `./gradlew <task>` to run it in every project that has it.

## Building

| Task                  | Projects        | What it does |
|-----------------------|-----------------|--------------|
| `build`               | all             | Compiles, tests and builds the jar, sources jar and javadoc jar |
| `jar`                 | all             | The mod jar in `build/libs/`, named `<mod_id>-<project>-<version>` |
| `remapJar`            | `fabric` (below 26) | The remapped Fabric jar, which is the one to ship on obfuscated versions |

## Runs

The run tasks come from the runs in `multiloaderSettings { runs { } }` (see [Runs](Runs)).

| Run                       | Fabric                     | NeoForge                     | Forge                                |
|---------------------------|----------------------------|------------------------------|--------------------------------------|
| your run `<name>`         | `run<Name>`                | `run<Name>`                  | `run<Type>` / `run<SourceSet><Type>` |
| e.g. `client`             | `:fabric:runClient`        | `:neoforge:runClient`        | `:forge:runClient`                   |
| e.g. `server`             | `:fabric:runServer`        | `:neoforge:runServer`        | `:forge:runServer`                   |
| `testmodClient`           | `:fabric:runTestmodClient` | `:neoforge:runTestmodClient` | `:forge:runTestmodClient`            |
| `testmodServer`           | `:fabric:runTestmodServer` | `:neoforge:runTestmodServer` | `:forge:runTestmodServer`            |
| `gameTests`               | `:fabric:runGameTests`     | `:neoforge:runGameTests`     | `:forge:runGametestGameTestServer`   |

Additional tasks:

| Task                                 | Project   | What it does |
|--------------------------------------|-----------|--------------|
| `runData`                            | `datagen` | Generates data into `common/src/generated` (IDE: *Datagen Common Data*) |
| `runGametestData`                    | `forge`   | Generates the game test mod's data, run before the game test server |
| `copyGametestGeneratedData`          | `forge`   | Copies that data into the game test resources |

## Publishing

| Task                  | Projects                       | What it does |
|-----------------------|--------------------------------|--------------|
| `publish`             | `common`, loader projects      | Publishes to the Maven repository from `MAVEN_URL`, see [Maven Publishing](Maven-Publishing) |
| `publishToMavenLocal` | `common`, loader projects      | Publishes to `~/.m2` |
| `publishMods`         | loader projects with Mod Publishing | Uploads to all enabled platforms, see [Mod Publishing](Mod-Publishing) |
| `publishCurseforge`   | loader projects with CurseForge enabled | Uploads to CurseForge |
| `publishModrinth`     | loader projects with Modrinth enabled   | Uploads to Modrinth |

## IDE

IntelliJ IDEA gets one Gradle run configuration per run, named `<Project> <display name>`, e.g.
*Fabric Client* or *Datagen Common Data*. They appear after a Gradle sync and simply call the
tasks above.
