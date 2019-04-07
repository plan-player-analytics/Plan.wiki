![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Project Set-Up

Page version: **4.8.1**

1. Fork the Plan repository & Clone that repository to your workstation.  
Here is a [Tutorial](https://help.github.com/articles/fork-a-repo/).

2. Open `/Plan/` project folder inside the repository you just downloaded in your favorite IDE.  
Most IDEs will sync the workspace and you can start working on the project.

If you're having issues join [Discord](discord.gg/yXKmjzT) or open an issue and I'll help you out.

## Building

The project is split into 8 modules.

Module | Description
-- | --
`api` | Easily available API that is distributed via a maven repository
`extension` | Module for registering built in extensions that use DataExtension API
`common` | System related abstractions and main logic is in this package. Most work is done here.
`bukkit` | Bukkit/Spigot/Paper related classes
`bungee` | BungeeCord related classes
`sponge` | Sponge related classes
`velocity` | Velocity related classes
`plugin` | Module for shading all other modules into a single jar

Plan uses [Dagger](https://google.github.io/dagger/) for dependency injection.  

Your IDE may be complaining about `DaggerPlanBukkitComponent` or another `Dagger###Component` class not being available.  
Make sure that `/<module>/build/generated/` is included as a Generated Sources root.

# Building and testing

To build a new plugin artifact to use on servers, use
```
gradle shadowJar
```
The artifact will be placed in `/repo_root/Plan/builds/`

To run tests, use
```
gradle test
```

To run CheckStyle checks run
```
gradle checkstyleMain checkstyleTest
```

> **Maven Local Dependencies**  
> `mavenLocal()` is not included in the repositories of main build.gradle.  
> If you need locally installed dependencies, add it to the main build.gradle for test builds.

# PlanPluginBridge Project Setup

> **IMPORTANT** 
> 
> This is not required to work on `Plan`, and is only required if you want to change things inside `PlanPluginBridge`

Since PlanPluginBridge uses a collection of other plugins, some of them can not be found in any maven repositories.

- [More instructions on setting up PlanPluginBridge maven project](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/PlanPluginBridge-Project-Set-Up)