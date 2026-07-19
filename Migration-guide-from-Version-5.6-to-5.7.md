![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)

# Migration guide from Version 5.6 to 5.7

5.7 changes how the Theme system works, so you may need to do some manual steps. If you are using default theme and default theme colors in light mode, no changes are necessary.

## If you have modified theme.yml

- World pie colors are copied automatically to config.yml. You can copy the other colors you're using to the new Theme editor manually and then delete theme.yml. See https://github.com/plan-player-analytics/Plan/wiki/Themes on how to use the Theme Editor

## If you use night mode by default

- Default behavior for night mode is now set in the config under `Display_options.Night_mode` rather than having `night` as default color. With this setting as `true`, any new users will see the website in night mode when they first open it. Set `Display_options.Theme` to `default` if you have it set as `night`

# Older versions

- [[Migration guide from Version 5.5 to 5.6]]