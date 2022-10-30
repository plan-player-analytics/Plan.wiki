![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)

# APIv5 - DataExtension API Examples

> Images on this page have been taken using redesigned interface that will arrive in version 5.0

<table>
<thead>
<tr><th>Code</th><th>Player page / Server Page</th></tr>
</thead>
<tbody>
<tr><td>Shift + Scroll to scroll the table sideways</td><td>

```
// Code block to see the images clearly
```

</td></tr>
<tr><td>

```
@PluginInfo(
        name = "Example Extension",
        iconName = "check-circle",
        iconFamily = Family.REGULAR,
        color = Color.PURPLE
)
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63327645-3e754080-c337-11e9-9c86-404e04da6c67.png)
----
![image](https://user-images.githubusercontent.com/24460436/63327645-3e754080-c337-11e9-9c86-404e04da6c67.png)

</td></tr>
<tr><td>

```
@BooleanProvider(
        text = "Displayed"
)
public boolean displayed(UUID playerUUID) {
    return true;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63327773-87c59000-c337-11e9-857f-db721697d1ec.png)
----
![image](https://user-images.githubusercontent.com/24460436/63327822-9dd35080-c337-11e9-9c4d-f04a1584c76d.png)

</td></tr>
<tr><td>

```
@BooleanProvider(
        text = "Displayed"
)
public boolean displayed(UUID playerUUID) {
    return false;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63327880-bd6a7900-c337-11e9-8843-8ffa0054eb0a.png)
----
![image](https://user-images.githubusercontent.com/24460436/63327910-ceb38580-c337-11e9-8029-cba002d07d8e.png)

</td></tr>
<tr><td>

```
@BooleanProvider(
        text = "Description",
        description = "This provider has a description"
)
public boolean description(UUID playerUUID) {
    return true;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328077-2225d380-c338-11e9-8959-7b186ed59c73.png)
----
![image](https://user-images.githubusercontent.com/24460436/63328131-41246580-c338-11e9-827e-49b8487b31fc.png)

</td></tr>
<tr><td>

```
@BooleanProvider(
        text = "Shown in player table",
        showInPlayerTable = true
)
public boolean showInPlayerTable(UUID playerUUID) {
    return true;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328234-77fa7b80-c338-11e9-9710-430c1a9eb550.png)
----
![image](https://user-images.githubusercontent.com/24460436/63328358-ad06ce00-c338-11e9-96dc-8e2c50114941.png)

</td></tr>
<tr><td>

```
@NumberProvider(
        text = "Number"
)
public long number(UUID playerUUID) {
    return 5;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328482-e9d2c500-c338-11e9-9c22-03698176d63b.png)
----
![image](https://user-images.githubusercontent.com/24460436/63328515-fa833b00-c338-11e9-8cb9-162d0021424d.png)
![image](https://user-images.githubusercontent.com/24460436/63328524-feaf5880-c338-11e9-90e8-ccf399f0b46a.png)

</td></tr>
<tr><td>

```
@NumberProvider(
        text = "Timestamp",
        format = FormatType.DATE_SECOND
)
public long timestamp(UUID playerUUID) {
    return System.currentTimeMillis();
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328602-1850a000-c339-11e9-8374-56322f2927b9.png)
----
Nothing

</td></tr>
<tr><td>

```
@NumberProvider(
        text = "Time",
        format = FormatType.TIME_MILLISECONDS
)
public long time(UUID playerUUID) {
    return TimeUnit.DAYS.toMillis(31) + 3333333;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328662-328a7e00-c339-11e9-9272-decbe62bbbd3.png)
----
![image](https://user-images.githubusercontent.com/24460436/63328679-3ae2b900-c339-11e9-8589-8def408aba66.png)

</td></tr>
<tr><td>

```
@DoubleProvider(
        text = "Decimals"
)
public double decimals(UUID playerUUID) {
    return 4321.43241325342;
}
```

</td><td>

![image](https://user-images.githubusercontent.com/24460436/63328863-93b25180-c339-11e9-9b1b-d3ed21b31c6a.png)
----
to be continued after image upload rate limit is reset

</td></tr>
<tr><td>

```

```

</td><td>

![Example]()
![Example]()

</td></tr>
</tbody>
</table>