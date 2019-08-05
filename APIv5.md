![Plan Header](http://puu.sh/AXSg7/5f2f78c06c.jpg)
# Plan API version 5

Welcome to using Plan API v5.

<details>
<summary><b>API module dependency information</b></summary>

Plan API is distributed via Bintray repository:
```
<repository>
    <snapshots>
        <enabled>false</enabled>
    </snapshots>
    <id>bintray-rsl1122-Plan-repository</id>
    <name>bintray</name>
    <url>https://dl.bintray.com/rsl1122/Plan-repository</url>
</repository>
```

```
<dependency>
    <groupId>com.djrapitops</groupId>
    <artifactId>Plan-api</artifactId>
    <version>...</version>
</dependency>
```

Dependency version information can be found here:
https://bintray.com/rsl1122/Plan-repository/Plan-API

Remember to add `"Plan"` as a softdependency to your plugin information (plugin.yml / Plugin annotation).

> All Plan API related things should be done in it's own class to avoid NoClassDefFoundError if Plan is not installed. 

</details>

- [Javadocs for the API](https://plan-player-analytics.github.io/Plan/api/)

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

## DataExtension API

- [Documentation for DataExtension API](https://github.com/plan-player-analytics/Plan/wiki/APIv5---DataExtension-API)
- **Since:** 4.8.0

DataExtension API is for adding data of plugins to Plan. The provided data is placed in Plan database, so that it can be accessed on servers in the network. The values are displayed on the web panel, and so server admins get a more complete picture of what is going on their server. In addition basic calculations are performed on the provided values, such as totals, averages and percentages.

## Query API

- [Documentation for Query API](https://github.com/plan-player-analytics/Plan/wiki/APIv5-Query-API)
- **Since:** 4.9.0

Query API is for performing SQL queries and statements on the Plan database. The API is intended for those who want to store data of their plugins for DataExtension API in the Plan database (in case they don't have their own storage) or want to use Plan data.

## APIv4

Older API is still available on the plugin, although it requires manual installation of the full plugin as dependency.

- [Documentation for PluginData API](https://github.com/plan-player-analytics/Plan/wiki/APIv4)
- [PlanAPI interface](https://github.com/plan-player-analytics/Plan/blob/master/Plan/common/src/main/java/com/djrapitops/plan/api/PlanAPI.java)

> **Deprecation Warning**  
> Plan API will be deprecated in the near future. While it will still be available, its functionality will be routed to the new APIs when it becomes possible.  
> The old API has not been stable in the past, and stability of the old API can not be guaranteed in the future, hence the deprecation.
> PluginData API is eventually to be replaced by the DataExtension API, so it is not recommended to implement new things using the old API
