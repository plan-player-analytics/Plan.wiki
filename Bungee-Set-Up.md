![Plan Header](https://puu.sh/vQyow.jpg)
# Bungee Set-Up

This is the Set-Up tutorial for Bungee Networks. If you're installing the plugin on a single Bukkit Server refer to [[Bukkit Set-Up]]

## Steps

1. Create a MySQL Database for Plan
2. Install Plan on the Bungee server
3. Install Plan on the Bukkit servers
4. Set-Up Bukkit-Bungee connection

## Create a MySQL Database for Plan
Create a new database in your MySQL with `CREATE DATABASE _dbname_`

## Install Plan on the Bungee server

1. Place the .jar in the plugins folder and restart the server
2. Change the config settings:
   - `IP` | Change this to the Address or IP used to connect to your bungee server directly (Without port)
   - Database Settings | Change these to the settings of the Database you just created.
   - `WebServer.Port` | Change to a suitable port and open the port in the firewall.
3. Reload the plugin with /planbungee reload

> /planbungee reload is available even if plugin fails to enable.

## Install Plan on the Bukkit servers

**NOTE: Do not copy-paste ServerInfoFile.yml**: This file stores ServerUUID which differentiates servers from each other. Same ServerUUID will lead to Bungee sending same config settings to two servers!

1. Place the .jar to the plugins folder and restart the bukkit server.
2. Change the WebServer.Port to a free port for the API WebServer (You can change this again easier after the installation)  
If the Bukkit server is not local, open the firewall for the port. 
3. If IP in your server.properties is empty, you should change `AlternativeIP `to an address or IP that points to this server.

## Set-Up Bukkit-Bungee Connection

### Enable Bungee Set-up mode

- Use `/planbungee setup` to enable setup mode on Bungee

### Bukkit & Bungee are located on the same machine

On each Bukkit server, use `/plan m setup <BungeeAddress>` command.  
You can find BungeeAddress in the start-up log of the Plan on Bungee.  

This will attempt to connect to the Bungee server, if successful the Bungee server will send it's ping, as well as config settings.

### Bukkit & Bungee are located on different machines

**Ensure that:**  
- MySQL settings on Bungee are not using localhost
- MySQL accepts connections from outside the machine it is running on
- The user in Bungee config does not prevent login from outside the machine
- Bukkit has an address that is NOT localhost or empty (http://:8804)
  - This can be done by setting AlternativeIP Link as: `<nonLocalhostIP>:%port%`

On each Bukkit server, use `/plan m setup <BungeeAddress>` command.  
You can find BungeeAddress in the start-up log of the Plan on Bungee.  

This will attempt to connect to the Bungee server, if successful the Bungee server will send it's ping, as well as config settings.


In case of a set-up malfunction contact discord for support:
[Discord Support](https://discord.gg/yXKmjzT)

### For further configuration refer to:
- [[Bungee Configuration]]
- [[Bukkit Configuration]]
- [Commands & Permissions](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/Commands-%26-Permissions)