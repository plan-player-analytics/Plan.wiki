![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)
# Plan API version 5

Welcome to using Plan API v5.

[![](https://jitpack.io/v/plan-player-analytics/Plan.svg)](https://jitpack.io/#plan-player-analytics/Plan)  
Plan API is distributed via [Jitpack](https://jitpack.io/#plan-player-analytics/Plan) 

```xml
<repository>
    <id>jitpack</id>
    <url>https://jitpack.io</url>
</repository>
```
```xml
<dependency>
    <groupId>com.github.plan-player-analytics</groupId>
    <artifactId>Plan</artifactId>
    <version>{jitpack tag}</version>
    <scope>provided</scope>
</dependency>
```

- See latest version number from https://github.com/plan-player-analytics/Plan/tags
- It is best to place jitpack as the last repository if you have multiple.
- Remember to add `"Plan"` as a softdependency to your plugin information (plugin.yml / Plugin annotation).

> 💡 All Plan API related things should be done in it's own class to avoid NoClassDefFoundError if Plan is not installed. 

- [Javadocs for the API](https://plan-player-analytics.github.io/Plan/api/)

### Table of contents

- DataExtension API
- Query API
- PageExtension API
- Checking that needed capabilities of the API are available
- Listening for Plan reloads

## DataExtension API

- [Getting started with DataExtension API](https://github.com/plan-player-analytics/Plan/wiki/DataExtension-API---Getting-started)
- [Documentation for DataExtension API](https://github.com/plan-player-analytics/Plan/wiki/APIv5---DataExtension-API)
- **Since:** 4.8.0

DataExtension API is for adding data of plugins to Plan. The provided data is placed in Plan database, so that it can be accessed on servers in the network. The values are displayed on the web panel, and so server admins get a more complete picture of what is going on their server. In addition basic calculations are performed on the provided values, such as totals, averages and percentages.

## Query API

- [Getting started with Query API](https://github.com/plan-player-analytics/Plan/wiki/Query-API-Getting-started)
- [Documentation for Query API](https://github.com/plan-player-analytics/Plan/wiki/APIv5-Query-API)
- **Since:** 4.9.0

Query API is for performing SQL queries and statements on the Plan database. The API is intended for those who want to store data of their plugins for DataExtension API in the Plan database (in case they don't have their own storage) or want to use Plan data.

## PageExtension API

- [Documentation for PageExtension API](https://github.com/plan-player-analytics/Plan/wiki/APIv5-PageExtension-API)
- **Since:** 5.1 build 474

PageExtension API is for adding more content to the Plan website. The API is intended for those who want to add new pages or expand the amount of information available on the website.


## Checking that needed capabilities of the API are available

`CapabilityService#hasCapability(String)` allows you to ensure that Plan version on the server has all the API capabilities you need.

<details>
<summary>Example usage</summary>

```
class ClassWhereYouDoAllPlanThings {
    
    public boolean areAllCapabilitiesAvailable() {
        try {
            CapabilityService capabilities = CapabilityService.getInstance();
            return capabilities.hasCapability("DATA_EXTENSION_VALUES") && ...;
        } catch (NoClassDefFoundError e) {
            return false;
        }
    }

    public void doOtherPlanThings() {...}

}
```

</details>

If something requires a Capability, it is mentioned in the documentation on this wiki like this:

> Requires `DATA_EXTENSION_TABLES` capability

Capability names can be found in [`api/com.djrapitops.plan.capability.Capability`](https://github.com/plan-player-analytics/Plan/blob/master/Plan/api/src/main/java/com/djrapitops/plan/capability/Capability.java) enum. (Please note that this class is package private to avoid direct calls that might lead to NoSuchFieldError.)

## Listening for Plan reloads

`CapabilityService#registerEnableListener(Consumer<Boolean>)` can be used to be notified via a callback when Plan reloads.

<details>
<summary>Example usage</summary>

```
CapabilityService.getInstance().registerEnableListener(
    isPlanEnabled -> {
        if (isPlanEnabled) // Register DataExtension again
    }
)
```

</details> 