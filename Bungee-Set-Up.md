![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Bungee Set-Up

This is the Set-Up tutorial for Bungee Networks. If you're installing the plugin on a single Bukkit Server refer to [[Bukkit Set-Up]]

## Steps

1. Create a MySQL Database for Plan
2. Install Plan on the Bungee server
3. Install Plan on the Bukkit servers
4. Set-Up Bukkit-Bungee connection

## 1. Create a MySQL Database for Plan
Create a new database in your MySQL with `CREATE DATABASE _dbname_`

Make sure to `GRANT PRIVILEGES` to the MySQL user for the new database.

> Plan uses a plan_ prefix on all table names, so you can use an existing database.

## 2. Install Plan on the Bungee server

Place the .jar in the plugins folder and restart the server

### 2.1 Change the config settings:

#### 2.1.1 Server.IP

Change this to the Address or IP used to connect to your bungee server directly (Without port) - For example `play.exampleserver.com` or `123.123.4.5`  
![1](http://puu.sh/zu9tA/15410504a1.png)

#### 2.1.2 Database Settings 

Change these to the settings of the Database you just created.  
![2](http://puu.sh/zu9x5/9ccfb5428b.png)

In case Plan starts with MySQL-error about unrecognized timezone, [set up your default timezone for MySQL](https://stackoverflow.com/questions/26515700/mysql-jdbc-driver-5-1-33-time-zone-issue/44720416#44720416)

#### 2.1.3 WebServer.Port

Change to a suitable port and open the port in the firewall.  
![3](http://puu.sh/zu9yT/40433d2af6.png)

- [How to open a port on the firewall](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/Bukkit-Set-Up#step-3-open-port-from-firewall)

> **Pterodactyl users**  
> The port must be allocated to be accessible, see [Possible Additional Setup section](https://github.com/plan-player-analytics/Plan/wiki/Bungee-Set-Up#pterodactyl-users)

### 2.2 Reload the plugin 

`/planbungee reload`

> /planbungee reload is available even if plugin fails to enable so that you can change the config settings easily.

## 3. Install Plan on the Bukkit servers

**NOTE: Do not copy-paste ServerInfoFile.yml**: This file stores ServerUUID which differentiates servers from each other. Same ServerUUID will lead to Bungee sending same config settings to two servers!

1. Place the .jar to the plugins folder and restart the bukkit server.
2. **Change `Webserver.Port` setting to a free port.**
If the Bukkit server is not local, open the firewall for the port. 
3. If IP in server.properties is empty, you should change `AlternativeIP `to an address or IP that points to the specific Bukkit server.

More about these steps on [[Bukkit Set Up]]

## 4. Set-Up Bukkit-Bungee Connection

### 4.1 Enable Bungee Set-up mode

Use `/planbungee setup` to enable setup mode on Bungee  
![4](http://puu.sh/zu9CK/048e94b481.png)

### 4.2 Connect Bukkit to Bungee

On each Bukkit server, use `/plan m setup <BungeeAddress>` command.  
This will attempt to connect to the Bungee server. 

> BungeeAddress can be found in the start-up log of Plan on Bungee:  
> ![5](http://puu.sh/zu9L3/4c91abc94f.png)

If successful, Bungee will send it's Database settings & Plan will restart. Plan may restart again after checking the config settings found in the database.

If something goes wrong, you can debug the connection with `/planbungee con` and `/plan m con` - Two *OK*s means everything is set up and ready.

> **If Bukkit & Bungee are located on different machines**  
> Ensure that:  
> - MySQL settings on Bungee are not using localhost
> - MySQL accepts connections from outside the machine it is running on
> - The MySQL user in Bungee Plan config does not prevent login from outside the machine
> - Bukkit has an address that is NOT localhost or empty (http://:8804)
>   - This can be done by setting AlternativeIP Link as: `<nonLocalhostIP>:%port%`

### 4.3 Reload Plan Bungee

Use `/planbungee reload` to restart Plan on Bungee to ensure that Set-up is no longer allowed.  
You can also use `/planbungee setup` to disable the set-up mode.

In case of a set-up difficulties you can join discord for support:
[Discord Support](https://discord.gg/yXKmjzT)

## 5. (Optional) Protect the Website with a Login Prompt

In order to enable user authentication, HTTPS set up is required.  
This requires a Certificate to be installed in a Java Keystore:

- [[How to set up SSL Certificate|SSL Certificate (HTTPS) Set-Up]]

You can use the same Keystore on all servers.

### For further configuration refer to:
- [[Bungee Configuration]]
- [[Bukkit Configuration]]
- [Commands & Permissions](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/Commands-%26-Permissions)

## Possible additional Set up

### Pterodactyl users

On Pterodactyl the port Plan runs on needs to be allocated.

- Go to node category of your panel (http(s)://panel.domain.com`/admin/nodes`) & create a new node if you don't have one.
- Navigate to The node > `Allocation`
- On the right side in `Assign New Allocations`, put your IP Address (Alias is not necessary) & fill in the port(s) you wish to reserve (for all servers).
- Next, Choose a server from http(s)://panel.domain.fr/`admin/servers` & navigate to `Build Configuration` > `Allocation Management`
- Click on `Assign Additional Ports` and choose what port(s) you wish to assign to this server. Click `Update Build Configuration` to save changes.

After the steps change `Alternative_IP` settings in Plan config to point to the machine Pterodactyl is running on.

Only Bungee WebServer needs to be accessible from outside the machine, but other servers need to be able to communicate with each other.

### Azure or similar service

Make sure to [enable port forwarding on Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/nsg-quickstart-portal)

### (Set-up bug) Config restart loop

In some rare cases an odd symbol in the bungee config can cause an endless Plan restart loop on the Bukkit server, where Plan keeps restarting after checking the config settings from the Database.

This can be stopped by setting `Plugin.Configuration.Allow_bungeecord_to_manage_settings: false` in the Plan config.