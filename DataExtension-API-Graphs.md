![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)
# DataExtension API - Graphs

DataExtension Graph APIs require `DATA_EXTENSION_GRAPH_API` capability.

----

# 📈 `@GraphProvider` annotation

**Speciality:** Allows you to add sampled or historical data that's drawn as a line-graph.

Javadocs
- [GraphProvider](https://plan-player-analytics.github.io/Plan/api/com/djrapitops/plan/extension/annotation/GraphProvider.html)
- [graph package](https://plan-player-analytics.github.io/Plan/api/com/djrapitops/plan/extension/graph/package-summary.html)

Example use cases: 
- [Cumulative Payment history](https://github.com/plan-player-analytics/Extension-Tebex/blob/master/src/main/java/net/playeranalytics/extension/tebex/BuycraftExtension.java#L129-L152)
- [Player economy balance over time](https://github.com/plan-player-analytics/Extension-Vault/blob/master/src/main/java/net/playeranalytics/extension/vault/EconomyExtension.java#L72-L91)

Usage:

```java
@GraphProvider(
        displayName = "Balance over time", // Always required
        sampleInterval = 1, sampleIntervalUnit = TimeUnit.MINUTES,
        priority = 0,
        iconName = "chart-line",
        iconFamily = Family.SOLID,
        iconColor = Color.GREEN,
        xAxisType = XAxisType.DATE_MILLIS,
        xAxisSoftMin = 0, // Disabled if not given
        xAxisSoftMax = 2, // Disabled if not given
        yAxisSoftMin = 0,
        yAxisSoftMax = 2,
        supportsStacking = false,
        strategy = HistoryStrategy.NO_HISTORY,
        supportedAggregateFunctions = {MAX_PEAK, MAX_PEAK_OVER_TIME}
)
public PlayerGraphDataSource playerBalanceOverTime() {
    return new PlayerGraphDataSource() {
        @Override
        public Optional<DataPoint> getPoint(long currentTimestamp, UUID playerUUID, String playerName) {
            return Optional.of(new DataPoint(currentTimestamp, List.of(1.0)));
        }

        @Override // This method is called during registration and if DataPoint list increases length
        public List<SeriesMetadata> getSeriesMetadata() {
            return List.of(new SeriesMetadata(eco.currencyNamePlural(), "$", GraphFormatType.NONE, GraphColors.GREEN));
        }

        @Override // This method is not called (or required) with HistoryStrategy.NO_HISTORY
        public List<DataPoint> getPointHistory(long currentTimestamp, UUID playerUUID, String playerName) {
            return List.of();
        }
    };
}
```
```java
@GraphProvider(...)
public ServerGraphDataSource serverGraph() {
    return new ServerGraphDataSource() {
        @Override
        public Optional<DataPoint> getPoint(long currentTimestamp) {
            return Optional.of(new DataPoint(currentTimestamp, List.of(1.0)));
        }

        @Override
        public List<SeriesMetadata> getSeriesMetadata() {
            return List.of(new SeriesMetadata("Example", "cm", GraphFormatType.NONE, GraphColors.GREEN));
        }

        @Override
        public List<DataPoint> getPointHistory(long currentTimestamp) {
            return List.of();
        }
    };
}
```

> # This page is still under construction.