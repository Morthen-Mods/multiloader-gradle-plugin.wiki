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

## Custom placeholders

The keys in the map are free to choose. Values can be plain values or Gradle providers such as
`fabricLoaderVersion`.

## Escaping

- In `.json` and `.mcmeta` files, backslashes in the values are escaped.
- The expansion uses Gradle's `expand`, so any other literal `$` in a matched file has to be
  escaped as `\$`.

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
