# Minecraft Versions

The plugin supports **Minecraft 1.20.1 and newer**, release versions only. Snapshots,
pre-releases and release candidates are rejected. A version must look like `1.21.1` or `26.1`.

It picks the Java version and the toolchains from the Minecraft version:

| Minecraft      | Java (default) | Fabric                                 | `common`                       | `datagen`                     | NeoForge      |
|----------------|----------------|----------------------------------------|--------------------------------|-------------------------------|---------------|
| 1.20.1         | 17             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle Legacy (MCP)      | ModDevGradle Legacy (MCP)     | not supported |
| 1.20.2–1.20.4  | 17             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle (NeoForm)         | ModDevGradle (NeoForge)       | supported     |
| 1.20.5–1.21.x  | 21             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle (NeoForm)         | ModDevGradle (NeoForge)       | supported     |
| 26.1+          | 25             | `fabric-loom` (unobfuscated)           | ModDevGradle (NeoForm)         | ModDevGradle (NeoForge)       | supported     |

Forge always uses ForgeGradle 7. The plugin itself puts no version limit on Forge.

## What changes with the version

- **Java:** below 1.20.5 → 17, from 1.20.5 → 21, from 26.1 → 25. Override it with `javaVersion`
  (see [Configuration](Configuration)).
- **Obfuscation (Fabric):** below 26 the game is obfuscated. Fabric then uses `fabric-loom-remap`
  with official Mojang mappings, adds Fabric Loader and Fabric API as `modImplementation`, and
  [Mod Publishing](Mod-Publishing) uploads the `remapJar` output. From 26.1 on it uses
  `fabric-loom`, `implementation` and the plain `jar`. The `multi*` configurations follow this
  switch, see [Dependencies](Dependencies).
- **Legacy (1.20.1):** `common` and `datagen` use ModDevGradle Legacy with the MCP version
  `minecraft_version`. Interface injection (`interface.json`) is not applied there. The `multi*`
  configurations go into its `mod*` configurations, so mod dependencies get remapped. NeoForge
  fails with *NeoForge does not support Minecraft 1.20.1*.
- **Data runs (NeoForge and `datagen`):** from 1.21.4 on, `clientData { }` and `serverData { }`
  become the split `clientData`/`serverData` runs, before that a single `data` run. The same
  applies to the `data` run of the `datagen` project. The plugin does this for you (see
  [Runs](Runs)).
