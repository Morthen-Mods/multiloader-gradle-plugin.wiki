# Maven Publishing

Every subproject gets a `mavenJava` publication. You don't need to configure anything for it.

## Publication

| Field       | Value                                                    |
|-------------|----------------------------------------------------------|
| artifact id | `<mod_id>-<loader>`, e.g. `examplemod-fabric`, `examplemod-common` |
| version     | `<minecraft_version>-<version>`                          |
| group       | your project's `group`, e.g. from `gradle.properties`    |
| artifacts   | the jar, the sources jar and the javadoc jar             |

The test mod and game test variants are left out (see [Testmod and Gametest](Testmod-and-Gametest)).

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
