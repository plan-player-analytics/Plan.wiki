![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Localization

This article will tell you how you can change the messages seen in the plugin.

## Config setting
In the config, there is a setting for Locale.
Setting this to, for example FI, (Finnish) will attempt to use locale from inside the plugin jar.
Inside the plugin there are multiple locale files.

### Generating a locale file

- Set `Logging.Create_new_locale_file_on_next_enable` to `true` and `/plan reload`
- `locale.txt` should appear in `/plugins/Plan`
- This file will be used for locale when present.

To change the messages, only change the parts on the right, left ones are identifiers.

Some messages in the html pages are not loaded from the text file, and need to be changed seperately.
This can be done by copying the html files from the .jar to the plugin folder and editing them.

- [Available Locales](https://github.com/plan-player-analytics/Plan/tree/master/Plan/common/src/main/resources/assets/plan/locale)

## End
If you want to help me out with localizing the plugin to your language, you can translate the locale file to your language and send the contents to me in one way:
- Do a pull request 
- [Open an issue](https://github.com/Rsl1122/Plan-PlayerAnalytics/issues) 
- [Send me private message on spigot](https://www.spigotmc.org/members/rsl1122.122894/)
- [Discord Support](https://discord.gg/ZejAmkU)