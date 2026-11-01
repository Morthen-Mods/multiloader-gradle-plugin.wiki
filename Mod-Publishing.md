# Mod Publishing

`withModPublish { }` uploads your releases to **CurseForge** and **Modrinth**. You configure it
once in the root project. The plugin then sets up an upload in every loader project (`fabric`,
`neoforge`, `forge`) with the right file, loader and versions.

Under the hood it uses [mod-publish-plugin](https://github.com/modmuss50/mod-publish-plugin)
(`me.modmuss50.mod-publish-plugin`, version `2.2.1`). It ships with the multiloader plugin, so you
don't declare it.

## Quick start

`gradle.properties`:

```properties
curseforge_id=123456
modrinth_id=AbCdEfGh
```

`build.gradle.kts` (root):

```kts
multiloaderSettings {
    withModPublish {
        dependencies {
            fabric { requires("fabric-api") }
        }
    }
}
```

Then publish with the tokens in the environment:

```sh
CURSEFORGE_API=… MODRINTH_API=… ./gradlew publishMods
```

## Platforms

A platform is enabled as soon as its project id is set, either in `gradle.properties` or in the
platform block. Set one, the other or both.

| Platform   | Project id (`projectId`)             | Token (`accessToken`)              | Extra options              |
|------------|--------------------------------------|------------------------------------|----------------------------|
| CurseForge | gradle property `curseforge_id`      | environment variable `CURSEFORGE_API` | –                       |
| Modrinth   | gradle property `modrinth_id`        | environment variable `MODRINTH_API`   | `featured` (default `false`) |

```kts
withModPublish {
    curseforge {
        projectId = "123456"
    }
    modrinth {
        projectId = "AbCdEfGh"
        featured = true
    }
}
```

If `withModPublish { }` is used but neither project id is set, the plugin logs an error for each
loader project and uploads nothing.

> **Important:** Never put the tokens into `gradle.properties` or the build script that you
> commit. Keep them in environment variables or CI secrets.

## Release settings

All settings are shared by both platforms and all loaders.

| Setting                       | Type                   | Default                                   | Description |
|-------------------------------|------------------------|-------------------------------------------|-------------|
| `type`                        | release type           | `STABLE`                                  | `STABLE`, `BETA` or `ALPHA` (no import needed). |
| `changelog`                   | `String`               | content of `CHANGELOG.md` in the root project, or empty | Changelog text of the release. |
| `side`                        | `ModSide`              | `ModSide.CLIENT_AND_SERVER`               | Where the mod has to be installed, see [Sides](#sides). |
| `additionalMinecraftVersions` | `List<String>`         | empty                                     | Further Minecraft versions the file works with. `minecraft_version` is always included. |
| `onlyOn(Loader.…, …)`         | –                      | all loader projects                       | Uploads only for the given loaders. |
| `dryRun`                      | `Boolean`              | gradle property `mod_publish_dry_run`, else `false` | Runs everything without uploading, see [Dry run](#dry-run). |

```kts
import net.morthen.gradle.multiloader.api.Loader
import net.morthen.gradle.multiloader.api.ModSide

multiloaderSettings {
    withModPublish {
        type = BETA
        side = ModSide.CLIENT_ONLY
        additionalMinecraftVersions.addAll("26.1", "26.1.1")
        changelog = rootProject.file("changes/1.0.0.md").readText()
        onlyOn(Loader.FABRIC, Loader.NEOFORGE)
    }
}
```

You can call `withModPublish { }` several times. All calls configure the same settings.

## What gets uploaded

For each loader project the plugin fills in:

| Field                         | Value                                                              |
|-------------------------------|--------------------------------------------------------------------|
| File                          | The `jar` output. Fabric below Minecraft 26: the `remapJar` output. |
| Display name                  | The jar file name, e.g. `examplemod-fabric-26.1.2-1.0.0.jar`       |
| Version                       | The project version, e.g. `26.1.2-1.0.0`                           |
| Loader                        | The project's loader: `fabric`, `neoforge` or `forge`              |
| Minecraft versions            | `minecraft_version` plus `additionalMinecraftVersions`             |
| Java versions (CurseForge)    | `javaVersion`                                                      |
| Environment / sides           | from `side`                                                        |
| Release type, changelog       | from `type` and `changelog`                                        |

## Sides

`side` takes a `ModSide` (import `net.morthen.gradle.multiloader.api.ModSide`). It covers all
Modrinth environments. CurseForge only knows a *Client* and a *Server* tag, so several values
end up with the same tags there.

| `ModSide`                       | Meaning                                                           | Modrinth environment            | CurseForge tags  |
|---------------------------------|-------------------------------------------------------------------|---------------------------------|------------------|
| `CLIENT_AND_SERVER` (default)   | Client and server both need the mod                               | `CLIENT_AND_SERVER`             | Client, Server   |
| `CLIENT_ONLY`                   | All functionality is on the client                                | `CLIENT_ONLY`                   | Client           |
| `SERVER_ONLY`                   | All functionality is on the server, also in singleplayer          | `SERVER_ONLY`                   | Server           |
| `DEDICATED_SERVER_ONLY`         | Only on a dedicated server, nothing in singleplayer               | `DEDICATED_SERVER_ONLY`         | Server           |
| `SERVER_ONLY_CLIENT_OPTIONAL`   | Server needs it, client can install it for extras                 | `SERVER_ONLY_CLIENT_OPTIONAL`   | Client, Server   |
| `CLIENT_ONLY_SERVER_OPTIONAL`   | Client needs it, server can install it for extras                 | `CLIENT_ONLY_SERVER_OPTIONAL`   | Client, Server   |
| `CLIENT_OR_SERVER_PREFERS_BOTH` | Works on either side, extras if both have it                      | `CLIENT_OR_SERVER_PREFERS_BOTH` | Client, Server   |
| `CLIENT_OR_SERVER`              | Works on either side, no extras if both have it                   | `CLIENT_OR_SERVER`              | Client, Server   |
| `SINGLEPLAYER_ONLY`             | Only in singleplayer, nothing in multiplayer                      | `SINGLEPLAYER_ONLY`             | Client           |

## Dependencies

`dependencies { }` declares the relations shown on the platform pages. Dependencies are given by
**slug** (the project's name in its URL). By default the same slug is used on both platforms.

| Function             | Relation                                 |
|----------------------|------------------------------------------|
| `requires(…)`        | required dependency                      |
| `optional(…)`        | optional dependency                      |
| `incompatible(…)`    | incompatible mod                         |
| `embeds(…)`          | embedded (bundled) library               |

Each function takes one or more slugs, or one slug and a block to adjust it:

| Inside the block              | Effect                                                     |
|-------------------------------|------------------------------------------------------------|
| `curseforgeSlug = "…"`        | Different slug on CurseForge                               |
| `modrinthSlug = "…"`          | Different slug on Modrinth                                 |
| `curseforgeOnly()`            | Only add the dependency on CurseForge                      |
| `modrinthOnly()`              | Only add the dependency on Modrinth                        |

Dependencies outside a loader block apply to every loader. `fabric { }`, `neoforge { }` and
`forge { }` restrict the dependencies inside them to that loader. Loader blocks can't be nested.

```kts
withModPublish {
    dependencies {
        // every loader
        requires("example-lib")
        optional("example-addon") { modrinthOnly() }
        incompatible("example-conflict")

        // different slug per platform
        requires("other-lib") {
            curseforgeSlug = "other-lib-cf"
            modrinthSlug = "other-lib"
        }

        // only for one loader
        fabric {
            requires("fabric-api")
        }
        neoforge {
            embeds("example-embedded")
        }
    }
}
```

## Tasks

The tasks come from mod-publish-plugin and exist in every loader project with at least one
platform enabled:

| Task                 | What it does                                  |
|----------------------|-----------------------------------------------|
| `publishMods`        | Uploads to all enabled platforms              |
| `publishCurseforge`  | Uploads to CurseForge only                    |
| `publishModrinth`    | Uploads to Modrinth only                      |

`./gradlew publishMods` in the root project uploads every loader. `./gradlew :fabric:publishMods`
uploads only the Fabric file.

## Dry run

A dry run goes through everything except the upload and doesn't need tokens. It prints the
release details and copies the file to `<loader>/build/publishMods/<task>/`.

```sh
./gradlew publishMods -Pmod_publish_dry_run=true
```

Or permanently in the build script:

```kts
withModPublish {
    dryRun = true
}
```
