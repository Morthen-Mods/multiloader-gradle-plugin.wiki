# Maven Publishing

The `common` project and every loader project (`fabric`, `neoforge`, `forge`) get a `mavenJava`
publication. You don't need to configure anything for it. The `datagen` project is not published.

For uploads to CurseForge and Modrinth, see [Mod Publishing](Mod-Publishing).

## Publication

| Field       | Value                                                    |
|-------------|----------------------------------------------------------|
| artifact id | `<mod_id>-<loader>`, e.g. `examplemod-fabric`, `examplemod-common` |
| version     | `<minecraft_version>-<version>`, e.g. `26.1.2-1.0.0`     |
| group       | your project's `group`, e.g. from `gradle.properties`    |
| artifacts   | the jar, the sources jar and the javadoc jar             |

The artifact id uses the loader (`common`, `fabric`, `neoforge`, `forge`), while the jar file name
uses the project name. Both are the same as long as your subprojects are named after their
loader.

The test mod and game test variants are left out (see [Testmod and Gametest](Testmod-and-Gametest)).

The published Gradle module metadata carries the `io.github.mcgradleconventions.loader`
attribute, so Gradle consumers get the artifact for their loader.

## Repository

The target repository is read from environment variables. If `MAVEN_URL` is not set, no remote
repository is configured and `publishToMavenLocal` still works.

| Variable         | Description          |
|------------------|----------------------|
| `MAVEN_URL`      | Repository URL       |
| `MAVEN_USER`     | Username             |
| `MAVEN_PASSWORD` | Password or token    |

```sh
MAVEN_URL=https://maven.example.com/releases MAVEN_USER=me MAVEN_PASSWORD=secret ./gradlew publish
```

## Tasks

| Task                    | What it does                                               |
|-------------------------|------------------------------------------------------------|
| `publish`               | Publishes to the repository from `MAVEN_URL`               |
| `publishToMavenLocal`   | Publishes to the local Maven repository (`~/.m2`)          |

Run them in the root project to publish all projects, or in one project, e.g.
`./gradlew :fabric:publish`.
