# ![Plan Header](https://puu.sh/vQyow.jpg)

> As of 4.1.5 Plan uses stateless connections between Bukkit and Bungee.
> 
> This page is thus out-of-date.

This flowchart explains how Bukkit & Bungee communicate when Bukkit or Bungee enables.
There are two outcomes from the flowchart:
- Bukkit WebServer is running in Standalone mode
- Bukkit WebServer is running in WebAPI mode

These are really broad in terms of actual functionality when they're running in each mode, as multiple systems manage what each plugin does in the case that it is connected to the Bukkit/Bungee:
- [BukkitInformationManager](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/info/BukkitInformationManager.java) - Manages information flow to Bungee & WebServer
- [BungeeInformationManager](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/info/BungeeInformationManager.java) - Manages information flow to Bukkit servers & WebServer
- [BukkitServerInfoManager](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/info/server/BukkitServerInfoManager.java) - Manages server information in file & database
- [BungeeServerInfoManager](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/info/server/BungeeServerInfoManager.java) - Manages Bukkit connections & Bungee information in database

And for WebServer:
- [APIResponseHandler](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/webserver/APIResponseHandler.java) - Manages Responses on WebServer running in WebAPI-mode
- [ResponseHandler](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/systems/webserver/ResponseHandler.java) - Manages Responses on WebServer running in Standalone-mode, extends APIResponseHandler

## Flowchart

![Enable](https://raw.githubusercontent.com/Rsl1122/Plan-PlayerAnalytics/master/Plan/PlanEnable.jpg)

