![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Network and Connections

This wiki article attempts to give some insight on how Plan works on networks with more than one server.
It does so on an abstract level without going too far into implementation details or code.

### Example Setup

Here we have a Bungee server and 3 other servers. They are all connected to the same MySQL Database and can connect each other via the Plan WebServer running on each server.

![Example Setup](https://puu.sh/zyrhy/0cf1f7daf1.png) ![Example Setup Connections](http://puu.sh/zysBU/402b14bcba.png)

## Config Setting Tranfer

Plan transfers configuration settings from Bungee to other servers via the MySQL.  
When Plan enables, it reads all the settings and updates the config values.

![Bungee places config to DB](https://puu.sh/zysuu/c0ae8bca54.png) ![Server reads config on boot](https://puu.sh/zysvD/5e686c822f.png)

## Network page, Servers tab

The network page is updated from time to time. Each server updates their server box periodically and when Plan enables.  
Bungee then reads the contents when required.

![Network page part transfer](https://puu.sh/zys4b/b3f0546bd2.png)

## Server page (Uncached)

If the server page is not in the PageCache of the Bungee server, a request for it is made on the appropriate server.  
The server then analyzes it's data & places the server page in the database.  
Bungee is informed that the task is finished & it reads the page from the database, placing it into the cache.

![Server page generation request](https://puu.sh/zyrz5/8fa98e8057.png)

There are Four main steps the process can fail:
- Bungee can not connect the server
- The server fails to Analyze the data
- The server fails to place the page into the database
- The server fails to inform Bungee

## Player page

### Via WebServer

If the player page is not in the PageCache of the Bungee server, a request for it is made on the appropriate server - In this case an attempt is made to do it on the server the player is online on.  

After receiving the request, the server generates the page for the player and places it in the database.  
Then the server requests every server to generate a Plugins Tab for that player.

Finally, Bungee is informed and it pieces the page together.

![Player page generation request](https://puu.sh/zyrVM/98464cfdd4.png)

There are Four main steps the process can fail, but in this case Bungee makes an effort to not fail:
- Bungee can not connect ANY server
- ALL servers fail to Process the player's data
- ALL server fail to place the page into the database
- ALL servers fail to inform Bungee

### Via Command

When using a command `/plan inspect [name]`, the process is similar to the process when the page is requested via the WebServer.

If the Player is not online the page is generated on the server the command was used on.

In this image the request to inform Bungee is visible.

![Player page via command](https://puu.sh/zysda/8a5d7790bf.png)

There are Three main steps this process can fail:
- The server fails to Process the player's data
- The server fails to place the page into the database
- The server fails to inform Bungee

In one case the process can lead to unexpected result ("Offline" when the player is online on another server)
- The server fails to connect to other servers to check where the player is online on

## Some Specifics

- The transfer of pages & config settings is done using the MySQL plan_transfer table.
- If a transfer fails (Connection to Bungee fails) the process is usually performed locally as a fallback. This can be seen on the /debug page as "Running locally" messages.
- Classes responsible for connections are in [com.djrapitops.plan.system.info.connection](https://github.com/Rsl1122/Plan-PlayerAnalytics/tree/master/Plan/src/main/java/com/djrapitops/plan/system/info/connection)-package
- [TransferOperations](https://github.com/Rsl1122/Plan-PlayerAnalytics/blob/master/Plan/src/main/java/com/djrapitops/plan/system/database/databases/operation/TransferOperations.java)