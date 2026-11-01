# Properties and Environment

Everything the plugin reads from `gradle.properties` or the environment, in one place.

## `gradle.properties`

Gradle properties can also be passed on the command line with `-P`, e.g.
`-Pmod_publish_dry_run=true`. Most of them can be overridden in `multiloaderSettings { }` (see
[Configuration](Configuration)).

| Property              | Needed by                       | Overridable with        | Description |
|-----------------------|---------------------------------|-------------------------|-------------|
| `minecraft_version`   | **always**                      | `minecraftVersion` (the property must still exist) | Minecraft version. Checked as soon as the plugin is applied. |
| `mod_id`              | **always**                      | `modId`                 | Mod id, also used for jar and artifact names. |
| `mod_name`            | **always**                      | `modName`               | Placeholder `${mod_name}`. |
| `mod_author`          | **always**                      | `modAuthor`             | Placeholder `${mod_author}`. |
| `mod_license`         | **always**                      | `modLicense`            | Placeholder `${mod_license}`. |
| `mod_description`     | **always**                      | `modDescription`        | Placeholder `${mod_description}`. |
| `neoform`             | `common` (1.20.2+)              | `neoformVersion`        | NeoForm version. |
| `neoforge`            | `neoforge`, `datagen` (1.20.2+) | `neoforgeVersion`       | NeoForge version. |
| `forge`               | `forge`                         | `forgeVersion`          | Forge version (without the Minecraft prefix). |
| `fabric_loader`       | `fabric`                        | `fabricLoaderVersion`   | Fabric Loader version. |
| `fabric_api`          | `fabric`                        | `fabricApiVersion`      | Fabric API version. |
| `curseforge_id`       | optional, Mod Publishing        | `curseforge { projectId }` | Enables the CurseForge upload. |
| `modrinth_id`         | optional, Mod Publishing        | `modrinth { projectId }`   | Enables the Modrinth upload. |
| `mod_publish_dry_run` | optional, Mod Publishing        | `dryRun`                | `true` runs the uploads as a dry run. |

The standard Gradle properties `group` and `version` are used as well: `group` for the Maven
publication, `version` as the second part of the project version `<minecraft_version>-<version>`.

## Environment variables

| Variable          | Used by                             | Description |
|-------------------|-------------------------------------|-------------|
| `MAVEN_URL`       | [Maven Publishing](Maven-Publishing) | Repository URL. Without it, no remote repository is configured. |
| `MAVEN_USER`      | [Maven Publishing](Maven-Publishing) | Username for the repository. |
| `MAVEN_PASSWORD`  | [Maven Publishing](Maven-Publishing) | Password or token for the repository. |
| `CURSEFORGE_API`  | [Mod Publishing](Mod-Publishing)     | CurseForge API token. Not needed for a dry run. |
| `MODRINTH_API`    | [Mod Publishing](Mod-Publishing)     | Modrinth API token. Not needed for a dry run. |
