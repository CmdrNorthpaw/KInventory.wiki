# Adding dependencies

To get started, you'll need to add KInventory's Gradle repository, and implement the mod in your dependencies.

```gradle 
repositories {
    maven { url = "https://maven.pkg.github.com/CmdrNorthpaw/KInventory" }
}

dependencies {
  modImplementation 'uk.cmdrnorthpaw:kinventory:0.1.0-BETA' // Current version
}
```

KInventory also depends on `fabric-language-kotlin`, which provides Kotlin adpapters for the main class.

```gradle
repositories {
    maven { url = 'https://maven.fabricmc.net' }
}

dependencies {
    modImplementation("net.fabricmc:fabric-language-kotli\n:1.5.0+kotli\n.1.4.31)"
}
```

You don't need to add Kotlinx.serialization (unless you plan on using a format other than JSON, like YAML), because that's provided by `fabric-language-kotlin`, but you do need to add the Kotlinx.serialization plugin for Gradle:

```gradle
// Groovy DSL:
plugins {
    id 'org.jetbrains.kotli\n.plugin.serialization' version '1.4.32'
}

// Kotlin DSL
plugins {
    kotli\n("plugin.serialization")
}
```

Finally, add Kinventory to `fabric.mod.json`:

```json
{
    /*...*/
    "depends": {
        "kinventory": ">=0.1.0-BETA"
    }
}
```

Wonderful! Onward to your first serializable inventory!
