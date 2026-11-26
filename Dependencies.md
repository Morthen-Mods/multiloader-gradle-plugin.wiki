# Dependencies

The plugin registers its own dependency configurations, the `multi*` buckets, in every
subproject. Declare your dependencies there and the plugin passes them on to the right
configuration of the loader toolchain. Mod jars that have to be remapped land in the `mod*`
configurations of Loom or ModDevGradle Legacy automatically, everything else in the plain Gradle
configurations.

```kts
dependencies {
    multiImplementation("com.terraformersmc:modmenu:11.0.5")
    multiCompileOnly("maven.modrinth:jei:…")
}
```

The same line works on every Minecraft version, obfuscated or not. You don't have to know whether
the project needs `modImplementation` or `implementation`.

## Buckets

| Bucket                 | Target without remapping | Target with remapping |
|------------------------|--------------------------|-----------------------|
| `multiApi`             | `api`                    | `modApi`              |
| `multiImplementation`  | `implementation`         | `modImplementation`   |
| `multiCompileOnly`     | `compileOnly`            | `modCompileOnly`      |
| `multiCompileOnlyApi`  | `compileOnlyApi`         | `modCompileOnlyApi`   |
| `multiRuntimeOnly`     | `runtimeOnly`            | `modRuntimeOnly`      |

The buckets only collect dependencies. They can't be resolved and aren't published themselves,
only the target configuration is.

## Where the dependencies go

| Project            | Minecraft      | Toolchain                  | Target                 |
|--------------------|----------------|----------------------------|------------------------|
| `fabric`           | below 26       | `fabric-loom-remap`        | `mod*` (remapped)      |
| `fabric`           | 26.1+          | `fabric-loom`              | plain                  |
| `common`/`datagen` | 1.20.1         | ModDevGradle Legacy (MCP)  | `mod*` (remapped)      |
| `common`/`datagen` | 1.20.2+        | ModDevGradle               | plain                  |
| `neoforge`         | 1.20.2+        | ModDevGradle               | plain                  |
| `forge`            | all            | ForgeGradle 7              | plain                  |

See [Minecraft Versions](Minecraft-Versions) for the toolchain per version.

How the bucket is connected to its target:

- **Plain targets and Loom:** the target configuration extends from the bucket
  (`extendsFrom`).
- **ModDevGradle Legacy:** the dependencies of the bucket are copied into the `mod*`
  configuration when it is resolved. ModDevGradle Legacy only remaps dependencies declared
  directly on its `mod*` configurations, not inherited ones.

## Why not `modImplementation` directly?

The `loader` is set inside the build script, so the plugin applies Loom or ModDevGradle only
after the script was evaluated. The `mod*` configurations are created by those plugins, so they
don't exist yet while the `dependencies { }` block runs:

- `modImplementation(...)` fails with *Unresolved reference 'modImplementation'*,
- `"modImplementation"(...)` fails because the configuration doesn't exist yet.

The `multi*` buckets are registered as soon as the plugin is applied in `plugins { }`, so they
exist while the script runs and Gradle generates type-safe accessors for them. This replaces the
earlier `afterEvaluate { "modImplementation"(...) }` workaround.

The same applies to the extensions of the loader plugins (`loom { }`, `neoForge { }`,
`minecraft { }`): they aren't available in the build script.

## Notes

- The buckets feed the `main` source set. The test mod and game test source sets see these
  dependencies through the `main` classpaths, see [Testmod and Gametest](Testmod-and-Gametest).
- Plain `implementation`, `compileOnly` & co. still work. Use them for dependencies that must
  never be remapped, e.g. plain Java libraries, or when you don't support obfuscated versions.
- Don't use plain `implementation` for mod jars on obfuscated versions: those have to be
  remapped. `multiImplementation` takes care of that.
- The plugin already adds the repositories for CurseForge (`curse.maven`) and Modrinth
  (`maven.modrinth`), see [Project Types](Project-Types#all-subprojects).
