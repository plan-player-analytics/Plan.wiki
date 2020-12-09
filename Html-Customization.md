![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Html Customization

> a File difference tool branch can be used for diffs on GitHub: 
> [View the HTML branch](https://github.com/Rsl1122/Plan-PlayerAnalytics/tree/html/Plan/src/main/resources)

The web pages of the plugin can be completely customized.

This means that you can add a links to important pages related to your server, change layout to some extent and more customization than bare config settings allow.

## How to get modifyable files

After you have used Plan for a while, the config.yml will have a `Customized_files` section.

- Set any file as `true`
- reload Plan 
- ❗ **access the page again** to place its resources in `/Plan/web/`-directory 
- (Or copy them from `Plan.jar/assets/Plan/web/`).

Afterwards you can modify the files in `/Plan/web/` and Plan will use them!

### Currently supported files:

- Everything inside the web folder inside the jar: [Web Resources](https://github.com/plan-player-analytics/Plan/tree/master/Plan/common/src/main/resources/assets/plan/web)
- Any files made customizable via [ResourceService](https://github.com/plan-player-analytics/Plan/wiki/APIv5-PageExtension-API)