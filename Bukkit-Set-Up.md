![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Setup on a Sponge/Bukkit based server

This is the Set-Up tutorial for game servers.  
If you're installing the plugin on a network (Proxy server, Bungee/Velocity) refer to [[Bungee Set-Up]]

## Step 1: Install

Place the .jar to the `plugins` or `mods` folder and restart the server

> If the plugin fails to enable, `/plan reload` is available to restart the plugin after config changes.

## Step 2: Change Webserver Port

Plan has a built in webserver - **extra web hosting provider is not required** if you have an open port on your server.

Default Webserver Port is **8804**.  
If 8804 is not available or you want to use another port, change `Webserver.Port` to another value.

```
Webserver:
  Port: 8804
```

**Reload the plugin after changing the port** `/plan reload`  
Make sure to use a Port that is not designated for another protocol like FTP or Java will fail to bind to the address.

### Unsure about which port to use?

If you hosting has limited the amount of ports available to you, try contacting their support for assistance.

> **Pterodactyl users**  
> The port must be allocated to be accessible, see [Possible Additional Setup section](https://github.com/plan-player-analytics/Plan/wiki/Bukkit-Set-Up#pterodactyl-users)

## Step 3: Open Port from Firewall

If you are using a firewall, make sure that the port you selected in the last step is open.

How to do this depends on the operating system and firewall program you have installed.

- [Windows Server 2012](https://support.rackspace.com/how-to/managing-the-windows-server-2012-firewall/)
- [Windows 10](http://www.tomshardware.co.uk/faq/id-3114787/open-firewall-ports-windows.html)
- [Linux/Debian iptables](https://wiki.debian.org/iptables)
- [Linux/Debian/Ubuntu uwf](https://wiki.debian.org/Uncomplicated%20Firewall%20%28ufw%29)

If you don't control your firewall, please contact your hosting for support on getting a port open that supports HTTP or HTTPS.

## Step 4: Check that the address is correct

Find the address in the Plan enable log on the console and try to access it with a browser.
```
[INFO]: [Plan] Webserver running on PORT #### (<Address is here>)
```
If you are unable to access the address, change `Webserver.Alternative_IP` settings to point to your machine (Don't replace `%port%`):
```
Webserver:
    Alternative_IP: true
        Address: "<address>:%port%"
```

For example if you connect to your server with `play.address.net:25565` change to `play.address.net:%port%`

If the page is still not accessible [try checking if the port is open](https://www.yougetsignal.com/tools/open-ports/).

## Step 5: (Optional) Protect the Website with a Login Prompt

In order to enable user authentication, HTTPS set up is required.  
This requires a Certificate to be installed in a Java Keystore:

- [[How to set up SSL Certificate|SSL Certificate (HTTPS) Set-Up]]

How to create users is also covered by the linked tutorial.

## Get a link to the website

After installation you can use `/plan analyze` command to get a link to the website.

# Possible additional set up
## Sponge

**On Sponge WebServer & Geolocation gathering is disabled by default**, enable it with `Webserver.Disable_Webserver: false`  
Geolocation can be enabled with `Data_gathering.Geolocations: true`

## Empty IP in server.properties
If IP in your server.properties is empty, you should change `Webserver.Alternative_IP.Address`to an address or IP that points to the Plan WebServer.  
For example if you connect to your server with play.address.net:25565 change it to `play.address:%port%`

After setting this set `Webserver.Alternative_IP`to true.

```
Webserver:
  ...
  Alternative_IP: true
    Address: play.address:%port%
```

> **%port%** is a placeholder that is automatically replaced with `Webserver.Port`.  
> You don't need to replace it unless you set up a routing rule on your domain.

## MySQL
Create a new database in your MySQL with `CREATE DATABASE _dbname_` and change the settings in the Plan config.

If you're using phpMyAdmin: [Creating a new Database on phpMyAdmin](http://webvaultwiki.com.au/Default.aspx?Page=Create-Mysql-Database-User-Phpmyadmin&NS=&AspxAutoDetectCookieSupport=1)

*If MySQL connection fails on plugin startup the plugin is disabled. You can restart it with /plan reload after changing the config.*

## Cauldron / Thermos / KCauldron

The SpecialSource library included in Cauldron uses ASM4. Updating it to the latest version is required.  
Instructions for updating to ASM5:
```
1. Navigate to the bin\net\md-5\SpecialSource\1.7-SNAPSHOT folder of the server
2. Delete the SpecialSource-1.7-SNAPSHOT.jar jar file
3. Download SpecialSource v1.7.4 from http://central.maven.org/maven2/net/md-5/SpecialSource/1.7.4/SpecialSource-1.7.4.jar
4. (KCauldron) Copy the jar file to the bin\net\md-5\SpecialSource\1.7-SNAPSHOT folder
4. (Cauldron / Thermos) Copy the jar file to the libraries\net\md-5\SpecialSource\1.7-SNAPSHOT folder
5. Rename the jar file you just copied to SpecialSource-1.7-SNAPSHOT.jar
```
[*copied from DiscordSRV wiki*](https://github.com/DiscordSRV/DiscordSRV/wiki/FAQ#fix-for-kcauldron)

## Pterodactyl users

On Pterodactyl the port Plan runs on needs to be allocated.

- Go to node category of your panel (http(s)://panel.domain.com`/admin/nodes`) & create a new node if you don't have one.
- Navigate to The node > `Allocation`
- On the right side in `Assign New Allocations`, put your IP Address (Alias is not necessary) & fill in the port(s) you wish to reserve (for all servers).
- Next, Choose a server from http(s)://panel.domain.fr/`admin/servers` & navigate to `Build Configuration` > `Allocation Management`
- Click on `Assign Additional Ports` and choose what port(s) you wish to assign to this server. Click `Update Build Configuration` to save changes.

After the steps change `Alternative_IP` settings in Plan config to point to the machine Pterodactyl is running on.

## Azure or similar service

Make sure to [enable port forwarding on Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/windows/nsg-quickstart-portal)

## For further configuration refer to:
- [[Bukkit Configuration]]
- [Commands & Permissions](https://github.com/Rsl1122/Plan-PlayerAnalytics/wiki/Commands-%26-Permissions)