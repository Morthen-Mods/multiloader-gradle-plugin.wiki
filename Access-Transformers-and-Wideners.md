# Access Transformers and Wideners

The plugin picks up access transformers, access wideners, class tweakers and interface
injection files on its own.

## Lookup

The plugin looks for these files in the `main` resources of the `common` project first and then
of the loader project. In both places it checks the resource root and `META-INF/`. The first
match wins.

## Files

| File                     | Used by                   | How to enable                                |
|--------------------------|---------------------------|----------------------------------------------|
| `accesstransformer.cfg`  | NeoForge, Forge, datagen  | automatic, if the file exists                |
| `interface.json`         | common, NeoForge, datagen | automatic, if the file exists                |
| `<mod_id>.classtweaker`  | Fabric                    | `modifierType = ModifierType.CLASS_TWEAKER`  |
| `<mod_id>.accesswidener` | Fabric                    | `modifierType = ModifierType.ACCESS_WIDENER` |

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
