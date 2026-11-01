# Troubleshooting

The messages the plugin itself produces, and what to do about them.

## Build failures

| Message | Cause and fix |
|---------|---------------|
| `'<version>' is not a release version. Snapshots, pre-release and release candidates are not supported.` | `minecraft_version` is not a release version such as `1.21.1` or `26.1`. |
| `The Multiloader plugin only supports Minecraft 1.20.1 and higher.` | `minecraft_version` is older than 1.20.1. |
| `Apply 'net.morthen.gradle.multiloader' to the root project as well (project :<name>)` | The plugin is applied in a subproject, but only declared with `apply false` (or not at all) in the root project. Apply it in the root `plugins { }` block. |
| `Run '<name>' has no type` | A run in `runs { }` has no type. Call `client()`, `server()`, `clientData { }`, `serverData { }` or `gameTestServer()`, or set `type`. |
| `Run '<name>': <TYPE> is not supported by <LOADER> on Minecraft <version>. Use onlyOn(...) to restrict it.` | The run type doesn't exist on that loader, e.g. `CLIENT_GAMETEST` on NeoForge or Forge. Restrict the run with `onlyOn(...)`. |
| `Forge allows one run per type and source set: '<a>' and '<b>' both are <type> on <source set>` | Two runs have the same type and source set. On Forge the task name only depends on these two, see [Runs](Runs#gradle-tasks). Restrict one of them with `onlyOn(...)`. |
| `NeoForge does not support Minecraft 1.20.1` | A `neoforge` project on Minecraft 1.20.1. Remove it or use Forge. |
| `Loader blocks can't be nested: <a> { } inside <b> { }` | In `withModPublish { dependencies { } }`, a loader block is inside another one. |
| `Run name '<name>' is invalid! It must match [a-zA-Z][\w-]*` | From ModDevGradle: the run name contains characters NeoForge doesn't accept. |

Gradle also fails when a required value has no value, with a message saying the property *has no
value available*. Typical causes:

- `loader` is not set in a subproject's `multiloader { }` block,
- a required entry is missing in `gradle.properties` (see
  [Properties and Environment](Properties-and-Environment)), e.g. `fabric_api` for a `fabric`
  project or `mod_license` for any project,
- a data run has no `outputDirectory`,
- a token (`CURSEFORGE_API`, `MODRINTH_API`) is missing during a real (not dry) upload.

## Logged errors

These are logged as errors, but the build continues:

| Message | Cause and fix |
|---------|---------------|
| `Loaded mods for run '<name>' are empty, set at least the one modId with: loadedMods.add(modId)` | A run has no `loadedMods`. On NeoForge it then loads every registered mod. Add `loadedMods.add(modId)`, see [Runs](Runs#loadedmods). |
| `withModPublish is configured, but neither curseforge_id nor modrinth_id is set. Nothing gets published for :<project>` | Mod Publishing is configured without a project id. Set `curseforge_id` and/or `modrinth_id`, see [Mod Publishing](Mod-Publishing#platforms). |

## Known issues

### `modImplementation` is unresolved (Fabric below Minecraft 26)

> [!WARNING]
> This is a known limitation of the current plugin version and will be fixed in a later version.
> Until then, use the workaround below.

On obfuscated versions (below 26, e.g. 1.21.11) mod dependencies have to go into
`modImplementation`, `modCompileOnly`, `modRuntimeOnly` & co., so that Loom remaps them. In the
normal `dependencies { }` block of a `fabric` project this doesn't work:

- `modImplementation(...)` fails with *Unresolved reference 'modImplementation'*,
- `"modImplementation"(...)` fails because the configuration doesn't exist yet.

The reason: the `loader` is set inside the build script, so the plugin applies Fabric Loom only
after the script was evaluated. Loom creates the `mod*` configurations when it is applied, so they
don't exist while the script runs and Gradle generates no accessors for them. For the same reason
the extensions of the loader plugins (`loom { }`, `neoForge { }`, `minecraft { }`) aren't
available in the build script.

**Workaround:** add the dependencies in an `afterEvaluate { }` block and write the configuration
name as a string:

```kts
afterEvaluate {
    dependencies {
        "modImplementation"("com.terraformersmc:modmenu:17.0.1")
    }
}
```

This block runs after the plugin applied Loom and before Loom remaps the mod dependencies.

Don't use `implementation` instead: mod jars for obfuscated versions have to be remapped by Loom.
From Minecraft 26.1 on there is nothing to remap, and plain `implementation` works without the
workaround.

## Other things to check

- **Run configurations missing in IntelliJ IDEA:** reload the Gradle project. They are created
  during the sync.
- **Placeholders not replaced:** the file must match one of the patterns passed to
  `applyMetadataReplacements`. Patterns without `**/` only match at the resource root, see
  [Metadata Placeholders](Metadata-Placeholders#patterns).
- **Access transformer from the loader project ignored:** a file with the same name in `common`
  wins, see [Access Transformers and Wideners](Access-Transformers-and-Wideners#lookup).
- **Mixins not applied on Forge:** list the mixin configs in `mixins` of the Forge project's
  `multiloader { }` block, see [Configuration](Configuration).
