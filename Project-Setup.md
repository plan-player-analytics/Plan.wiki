![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Project Set-Up

## Fork the Plan repository & Clone that repository to your workstation.

Here is a [Tutorial](https://help.github.com/articles/fork-a-repo/).

## Run Maven install goal for PlanPluginBridge

- Locate `PlanPluginBridge.jar` in the repository you just cloned. It is in `<repository-root>/PlanPluginBridge/`-folder.
- Run a Maven goal: `mvn install:install-file -Dfile=<path-to-PlanPluginBridge.jar>`  
This will install the plugin bridge into your local maven repository. The PluginBridge is a separate jar in order to reduce the dependencies that are required to work on the project.  
You can check [.travis.yml](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/.travis.yml) for up to date install command
- Rest of the dependencies should be downloaded automatically and you can start working on the project.

> Depending on your IDE there might be additional requirements to work on a Maven project. Check the IDE documentation on how to open a Maven project if you're having trouble.

## Possible Help

- [PlanPluginBridge](https://github.com/Rsl1122/Plan-PlayerAnalytics/tree/master/PlanPluginBridge) (jar Included in the Github repo)

- [Abstract Plugin Framework](https://github.com/Rsl1122/Abstract-Plugin-Framework/) (If not in Maven Central APF can be compiled with no extra dependencies)

[Installing 3rd party Maven artifacts manually](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html)

Other artifacts should exist in either Maven Central Repository or BungeeCord repository and will be downloaded automatically.

If you're having issues join [Discord](discord.gg/yXKmjzT) and I'll try to help you out.