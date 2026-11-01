# Access Transformers and Wideners

The plugin picks up access transformers, access wideners, class tweakers and interface
injection files on its own.

## Lookup

The plugin looks for these files in the `main` resource directories of the `common` project
first and then of the loader project. In each directory it checks the root and `META-INF/`. The
first match wins, so only one file of each kind is used. Put a file either in `common` (shared by
all loaders) or in the loader project, not in both.

## Files

| File                     | Used by                   | How to enable                                |
|--------------------------|---------------------------|----------------------------------------------|
| `accesstransformer.cfg`  | NeoForge, Forge, datagen  | automatic, if the file exists                |
| `interface.json`         | common, NeoForge, datagen | automatic, if the file exists (not on 1.20.1) |
| `<mod_id>.classtweaker`  | Fabric                    | `modifierType = ModifierType.CLASS_TWEAKER`  |
| `<mod_id>.accesswidener` | Fabric                    | `modifierType = ModifierType.ACCESS_WIDENER` |

- On Fabric, nothing is applied unless `modifierType` is set. If it is set but no file is found,
  no access widener is configured.
- The plugin only tells the toolchains where the files are. Your loader metadata still has to
  reference them where the loader expects it, e.g. `accessWidener` in `fabric.mod.json`.

## Fabric example

```kts
// fabric/build.gradle.kts
import net.morthen.gradle.multiloader.api.Loader
import net.morthen.gradle.multiloader.api.ModifierType

plugins {
    id("net.morthen.gradle.multiloader")
}

multiloader {
    loader = Loader.FABRIC
    modifierType = ModifierType.CLASS_TWEAKER   // looks for examplemod.classtweaker
}
```

## Example layout

```
common/src/main/resources/
├── META-INF/
│   └── accesstransformer.cfg   ← NeoForge, Forge, datagen
├── interface.json              ← common, NeoForge, datagen
└── examplemod.classtweaker     ← Fabric (with modifierType = CLASS_TWEAKER)
```
