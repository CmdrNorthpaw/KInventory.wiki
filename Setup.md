# Adding dependencies

KInventory uses the Modrinth Maven repository for development. To get started, you'll need to add the Modrinth Gradle repository, and implement the mod in your dependencies.

```gradle 
repositories {
    maven {
        name = "Modrinth"
        url = "https://api.modrinth.com/maven"
        content {
            includeGroup "maven.modrinth"
        }
    }
}

dependencies {
    modImplementation "maven.modrinth:kinventory:0.2.0"
}
```

KInventory also depends on `fabric-language-kotlin`, which provides Kotlin adpapters for the main class.

```gradle
repositories {
    maven { url = 'https://maven.fabricmc.net' }
}

dependencies {
    modImplementation("net.fabricmc:fabric-language-kotlin:1.7.1+kotlin.1.6.10")
}
```

You don't need to add Kotlinx.serialization (unless you plan on using a format other than JSON, like YAML), because that's provided by `fabric-language-kotlin`, but you do need to add the Kotlinx.serialization plugin for Gradle:

```gradle
// Groovy DSL:
plugins {
    id 'org.jetbrains.kotlin.plugin.serialization' version '1.6.10'
}

// Kotlin DSL
plugins {
    kotlin("plugin.serialization") version "1.6.10"
}
```

Finally, add Kinventory to `fabric.mod.json`:

```json
{
    "depends": {
        "kinventory": ">=0.2.0"
    }
}
```
