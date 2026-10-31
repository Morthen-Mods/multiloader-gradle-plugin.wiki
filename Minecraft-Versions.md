# Minecraft Versions

The plugin supports **Minecraft 1.20.1 and newer**, release versions only. Snapshots,
pre-releases and release candidates are rejected.

It picks the Java version and the toolchains from the Minecraft version:

| Minecraft      | Java (default) | Fabric                                 | `common` / `datagen`          | NeoForge      |
|----------------|----------------|----------------------------------------|-------------------------------|---------------|
| 1.20.1         | 17             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle Legacy (MCP)     | not supported |
| 1.20.2–1.20.4  | 17             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle (NeoForm)        | supported     |
| 1.20.5–1.21.x  | 21             | `fabric-loom-remap`, Mojang mappings   | ModDevGradle (NeoForm)        | supported     |
| 26.1+          | 25             | `fabric-loom` (unobfuscated)           | ModDevGradle (NeoForm)        | supported     |

- The Java version can be overridden with `javaVersion` (see [Configuration](Configuration)).
- NeoForge uses split `clientData`/`serverData` runs from 1.21.4 on and a single `data` run before
  that. The plugin does this for you (see [Runs](Runs)).
