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

**TODO**: Full list of Placeholders in each html file
