Let's start by adding UxUi and PacketEvents to your project. 

Gradle groovy DSL
```gradle
repositories {
    maven {'https://repo.papermc.io/repository/maven-public/'}
    maven {'https://repo.codemc.io/repository/maven-releases/'}
    maven { url 'https://jitpack.io' }
}

dependencies {  
    compileOnly 'io.papermc.paper:paper-api:VERSION'
    compileOnly 'com.github.retrooper:packetevents-spigot:VERSION'
    implementation 'net.craftoriya.ocejlot:packet-uxui:VERSION'
}
```

or kotlin DSL
```gradle
repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
    maven("https://repo.codemc.io/repository/maven-releases/")
    maven ("https://jitpack.io")
}

dependencies {  
    compileOnly ("io.papermc.paper:paper-api:VERSION")
    compileOnly ("com.github.retrooper:packetevents-spigot:VERSION")
    implementation ("com.github.OceJlot:PacketUxUi:VERSION")
}
```

Also use `compileOnly` if you have included it as a plugin.


# How to init with Kotlin?

For kotlin projects:
```kotlin
    override fun onEnable() {
        PacketUxUiAPI.init()
        val menuService = PacketUxUiAPI.getService()
    }
```
Or if you wanna init packetevents by yourself:
```kotlin
    override fun onLoad() {
        PacketEvents.getAPI().load
    }
    override fun onEnable() {
        PacketEvents.getAPI().init
        PacketUxUiAPI.init()
        val menuService = PacketUxUiAPI.getService()
    }
```

menuService is a kind of manager for working with menus, opening them to players, etc.