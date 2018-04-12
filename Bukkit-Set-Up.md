![Plan Header](https://puu.sh/vQyow.jpg)
# Bukkit/Sponge Set-Up

This is the Set-Up tutorial for Standalone Bukkit servers. If you're installing the plugin on a Bungee network refer to [[Bungee Set-Up]]

## Setting up Plan on a Sponge/Bukkit based server

1. Place the .jar to the mods/plugins folder and restart the server
2. After the Config file is created please make sure to change the WebServer.Port to desired Port
3. Open the port in your firewall (If you're using one), so that the webserver can be accessed using the server IP.
4. After setting the port, reload the plugin.
5. (Optional) To protect the website with a Login-prompt [[Set up SSL Certificate|SSL Certificate (HTTPS) Set-Up]]

> Since **4.1.5**:  
> If at any point the plugin fails to enable, /plan reload should still be accessible.

## Possible additional set up
### Sponge

On Sponge WebServer is disabled by default, enable it with `WebServer.DisableWebServer: false`  
Geolocation is also disabled by default, enable it with `Data.Geolocations: true`

### Empty IP in server.properties
If IP in your server.properties is empty, you should change `Commands.AlternativeIP`to an address or IP that points to the server. After setting this set `Commands.AlternativeIP.Enabled`to true.

For example if you connect to your server with play.address.net:25565 change `Commands.AlternativeIP` to `play.address:%port%`
(**Leave %port% as it is**) You can also create another CNAME entry that points directly to the Plan WebServer Port (e.g. plan.address.net)

### MySQL
Create a new database in your MySQL with `CREATE DATABASE _dbname_` and change the settings in the Plan config.

If you're using phpMyAdmin: [Creating a new Database on phpMyAdmin](http://webvaultwiki.com.au/Default.aspx?Page=Create-Mysql-Database-User-Phpmyadmin&NS=&AspxAutoDetectCookieSupport=1)

*If MySQL connection fails on plugin startup the plugin is disabled*

### Pterodactyl users

In order to access the Plan WebServer running on the Minecraft server, you need to add additional allocations for the port.

### Azure or similar service

Make sure to enable port forwarding [Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/nsg-quickstart-portal)

### For further configuration refer to:
- [[Bukkit Configuration]]
- [Commands & Permissions](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/Commands-%26-Permissions)