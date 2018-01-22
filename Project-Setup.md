![Plan Header](https://puu.sh/vQyow.jpg)
# Project Set-Up

> Changes are underway to allow easier set up for the project, as currently the set up can get tricky. These changes will be merged to `master`-branch when 4.2.0 comes live.

## After 4.2.0

### Fork the Plan repository & Clone that repository to your workstation.

Here is a [Tutorial](https://help.github.com/articles/fork-a-repo/).

### Run Maven install goal for PlanPluginBridge

- Locate `PlanPluginBridge.jar` in the repository you just cloned. It is in `<repository-root>/PlanPluginBridge/`-folder.
- Run a Maven goal: `mvn install:install-file -Dfile=<path-to-PlanPluginBridge.jar>` - this will install the plugin bridge into your local maven repository. The PluginBridge is a separate jar in order to reduce the dependencies that are required to work on the project.
- Rest of the dependencies should be downloaded automatically and you can start working on the project.

> Depending on your IDE there might be additional requirements to work on a Maven project. Check the IDE documentation on how to open a Maven project if you're having trouble.

## Before 4.2.0

### 1. Fork & Clone the github repository.
### 2. Install some artifacts manually  
Currently no Private Maven Repository is available so some artifacts need to be installed manually.

- [Latest PaperSpigot](https://yivesmirror.com/downloads/paperspigot)

- [PlanPluginBridge](https://github.com/Rsl1122/Plan-PlayerAnalytics/tree/master/PlanPluginBridge) (jar Included in the Github repo)

- [Abstract Plugin Framework](https://github.com/Rsl1122/Abstract-Plugin-Framework/releases/)

[Installing 3rd party Maven artifacts manually](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html)

Other artifacts should exist in either Maven Central Repository or BungeeCord repository and will be downloaded automatically.

If you're having issues join the discord and I'll try to help you out.