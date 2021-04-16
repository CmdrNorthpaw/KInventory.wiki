# Adding dependencies

To get started, you'll need to add KInventory's Gradle repository, and implement the mod in your dependencies.

```gradle 
repositories {
    maven { url = "https://jitpack.io" }
}

dependencies {
  modImplementation 'com.github.cmdrnorthpaw:kinventory:0.1.0-BETA' // Current version
}
```

KInventory also depends on `fabric-language-kotlin`, which provides Kotlin adpapters for the main class.

```gradle
repositories {
    maven { url = 'https://maven.fabricmc.net' }
}

dependencies {
    modImplementation("net.fabricmc:fabric-language-kotlin:1.5.0+kotlin.1.4.31")
}
```

You don't need to add Kotlinx.serialization (unless you plan on using a format other than JSON, like YAML), because that's provided by `fabric-language-kotlin`, but you do need to add the Kotlinx.serialization plugin for Gradle:

```gradle
// Groovy DSL:
plugins {
    id 'org.jetbrains.kotlin.plugin.serialization' version '1.4.32'
}

// Kotlin DSL
plugins {
    kotlin("plugin.serialization") version "1.14.32"
}
```

Finally, add Kinventory to `fabric.mod.json`:

```json
{
    "depends": {
        "kinventory": ">=0.1.0-BETA"
    }
}
```

## Incompatibility with Loom
There is an unfortunate incompatibility between Loom and Kotlinx.serialization. Loom's remapping system has a bug which changes class signatures of serializable components, so that they won't compile if you add them via Gradle. To get around this, you need to add the library manually. Head over to (Releases)[https://github.com/CmdrNorthpaw/KInventory/releases], download `code.zip` from the binaries and extract it to `src/main/kotlin` in your mod dev folder. Then, add the Gradle dependencies: 

```gradle
dependencies {
  // Only needed if you do not already depend on the Fabric API
  modImplementation(include("net.fabricmc.fabric-api:fabric-events-lifecycle-v0:0.2.1+ca58154a7d"))
  
  modImplementation("net.fabricmc:fabric-language-kotlin:1.5.0+kotlin.1.4.31")
}
```
You can also remove the dependency on `KInventory` from your mod file, since technically KInventory is now a part of your mod.

There is [an open issue](https://github.com/FabricMC/fabric-loom/issues/365) on Loom's tracker, but until they fix that there's nothing I can do.

Wonderful! Now, let's learn about how KInventory works under the hood.
