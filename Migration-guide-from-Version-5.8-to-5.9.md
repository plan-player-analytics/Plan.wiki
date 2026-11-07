![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)

# Migration guide from Version 5.8 to 5.9

Most servers don't need to do anything before updating.

## Java 17

Plan 5.9 onwards requires Java 17 or higher. Install a newer Java version if you are running an older version.  
Newer Java runtime environments are usually installed via JDK - OpenJDK is available here: https://jdk.java.net/

Plugins using Plan API compiling with older Java should still function as before.

## snake_case to camelCase variable renaming in JSON endpoints

All /v1/ endpoints that included snake_case variables have been renamed to use camelCase. This also affects files created by JSON export.

If you're using Plan data and addressing some variable with a `_` in it, change it to camelCase. Commit with the changed variable names can be found from https://github.com/plan-player-analytics/Plan/commit/0b2f43eba5186add46c81872206967611af9283d

# Older versions

[[Migration guide from Version 5.7 to 5.8]]