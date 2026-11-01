# Metadata Placeholders

`applyMetadataReplacements` expands `${…}` placeholders in resource files when they are
processed. It covers all subprojects and all source sets. Only files matching the given patterns
are touched, and you can call it several times.

```kts
multiloaderSettings {
    applyMetadataReplacements(
        listOf("pack.mcmeta", "*.mixins.json", "fabric.mod.json", "META-INF/mods.toml", "META-INF/neoforge.mods.toml"),
        mapOf(
            "fabric_loader" to fabricLoaderVersion,   // providers are resolved automatically
            "neoforge_version" to neoforgeVersion,
            "forge_version" to forgeVersion,
        )
    )
}
```

The map is optional. `applyMetadataReplacements(listOf("fabric.mod.json"))` uses only the
built-in placeholders.

## Patterns

The patterns are Gradle's Ant-style patterns, matched against the path inside the resource
directory:

| Pattern                | Matches                                                   |
|------------------------|-----------------------------------------------------------|
| `fabric.mod.json`      | only `fabric.mod.json` at the resource root               |
| `*.mixins.json`        | every `*.mixins.json` at the resource root                |
| `META-INF/mods.toml`   | only `META-INF/mods.toml`                                 |
| `**/*.json`            | every JSON file in any directory                          |

## Built-in placeholders

These placeholders are always available:

| Placeholder            | Value                                              |
|------------------------|----------------------------------------------------|
| `${version}`           | Project version (`<minecraft_version>-<version>`)  |
| `${java_version}`      | `javaVersion`                                      |
| `${minecraft_version}` | `minecraftVersion`                                 |
| `${mod_id}`            | `modId`                                            |
| `${mod_name}`          | `modName`                                          |
| `${mod_author}`        | `modAuthor`                                        |
| `${mod_license}`       | `modLicense`                                       |
| `${mod_description}`   | `modDescription`                                   |

Because they are read for every `processResources` task, `mod_id`, `mod_name`, `mod_author`,
`mod_license` and `mod_description` must always be set.

## Custom placeholders

The keys in the map are free to choose. Values can be plain values or Gradle providers such as
`fabricLoaderVersion`. Custom keys with the same name as a built-in placeholder replace it for the
files of that call.

## Escaping

The expansion uses Gradle's `expand`, which is based on Groovy's template engine.

- Any literal `$` in a matched file that is not a placeholder has to be escaped as `\$`.
- For patterns ending in `json` or `mcmeta`, escape sequences already in the file (`\n`, `\"`,
  `\\`, …) are kept as they are, so JSON strings stay valid.
- In all other files, Groovy turns escape sequences into the characters they stand for, e.g.
  `\n` becomes a line break.

## Example: `fabric.mod.json`

```json
{
  "schemaVersion": 1,
  "id": "${mod_id}",
  "version": "${version}",
  "name": "${mod_name}",
  "description": "${mod_description}",
  "authors": ["${mod_author}"],
  "license": "${mod_license}",
  "depends": {
    "fabricloader": ">=${fabric_loader}",
    "minecraft": "${minecraft_version}",
    "java": ">=${java_version}"
  }
}
```
