![Plan Header](https://puu.sh/vQyow.jpg)
# Html Customization
The html web pages of the plugin can be completely customized.
The way you do this is by copying and editing the files from the .jar into the /plugins/Plan folder.

This means that you can add a links to important pages related to your server, change layout to some extent and more customization than bare config settings allow.

### Currently supported files:

**Html:**
- network.html (Network Page)
- server.html (Analysis Page)
- player.html (Inspect Page)
- players.html (Players Page)
- error.html (401, 403, 404, 500 error pages, as well as a couple information pages)

**JavaScript:**
- activityPie.js
- performanceGraph.js
- playerGraph.js
- punchCard.js
- resourceGraph.js
- serverPie.js
- tpsGraph.js
- worldGraph.js
- worldMap.js
- worldPie.js

**CSS:**
- main.css

Please note that [[Themes]] function by replacing default color variables in the .css and .html files and changing them may break the functionality.

## Placeholders

Some files contain placeholders that are replaced at runtime. They look like this: `${placeholder}`. JavaScript or CSS files do not contain placeholders.
Some Placeholders may contain page layout components that are calculated during analysis, usually because they contain more than a single element.

Placeholder list version: **4.0.5**

### error.html

Simple page used for Error pages and Analysis Notification.

${placeholder} | Description | Example
-- | -- | --
title | Title of the header on the Error page | 500 Internal Error
version | Version of Plan | 4.0.5
paragraph | More in depth error information, formatted to go inside `<p>` tags | -

### network.html

Page used for the /network page on BungeeCord systems.

${placeholder} | Description | Example
-- | -- | --
version | Version of PlanBungee | 4.0.5
networkName | Name of the Network defined in the Config | SuperCool Network
playersOnline | Number of players online at the moment of updating the page | 43
playersTotal | Total number of players found in the database | 4324
playersNewDay | New players that have registered today | 76
playersNewWeek | New players that have registered this week | 432
contentServers | Structure placeholder: Server blocks | -
playersOnlineSeries | Data for the Players Online Graph (HighCharts) | [324, 434, 543, ..., 345]
playersGraphColor | Color code for the graph color defined in the config | #1E90FF

### player.html

Page used for /player/PlayerName pages

${placeholder} | Description | Example
-- | -- | --
refresh (unused) | Date & time page was rendered | May 30, 15:02
playerName | Name of the Player | Rsl1122
worldPieColors | List of World Pie colors defined in the config | "#0099C6", "#66AA00", ..., "#329262"
gmPieColors | List of GM Drilldown colors defined in the config | "#438c99", "#639A67", "#D8EBB5", "#D9BF77"
version | Version of Plan | 4.0.5
networkName | Name of the Bungee network or Bukkit server depending on setup | SurvivalServer
playerClassification | Information about groups player belongs in separated with dots | Active/Inactive * (Banned) * (Operator)
nicknames | List of nicknames player has used | `* Name<br>* Name2`
geolocations | List of countries player has logged in from | `* Finland<br>* United States`
registered | Date user registered | May 30 2017, 15:02
lastSeen | Date user was last seen | Sep 26 2017, 13:43
sessionCount | Number of sessions player has | 64
playtimeTotal | Total playtime of the player | 52m 4s (Format depends on config)
sessionLengthMedian | Length of session at sessions / 2 | 14s (Format depends on config)
sessionLenghtLongest | Length of the longest session | 32m 54s (Format depends on config)
kickCount | Times player has been kicked | 0
playerKillCount | PvP kill count | 32
mobKillCount | Mob kill count | 324
deathCount | Number of deaths | 5
tableBodyActions | Table rows containing 3 values | Time, Action, Info
contentSessions | Structure placeholder: Contains session structure, either table or harmonica depending on config | -
sessionCountDay | How many sessions player has had in last 24h | 3
playtimeDay | How long player has played in last 24h | 32m 54s (Format depends on config)
sessionLengthLongestDay | Longest session in the last 24h | 32m 20s (Format depends on config)
sessionCountWeek | How many sessions player has had in last 7d | 3
playtimeWeek | How long player has played in last 7d | 32m 54s (Format depends on config)
sessionLengthLongestWeek | Longest session in the last 7d | 32m 20s (Format depends on config)
contentServerOverview | Structure placeholder: Contains data from each server on network | -
tabContentPlugins | Structure placeholder: Contains all boxes for plugins | -
timeZone | Offset to HighCharts timestamps | -2 (For GMT+2)
serverPieColors | Colors for server Pie in the config | "#0099C6", "#66AA00", ..., "#329262"
serverPieSeries | Data for HighCharts pie | -
worldPieSeries | Data for Overview tab server pie | -
gmSeries | Drilldown data for Overview tab server pie | -
punchCardSeries | Data for Puchcard graph on first tab | -
sessionTabGraphViewFunctions | JavaScript method calls to draw Session tab WorldPies | -


**TODO** players.html, server.html
