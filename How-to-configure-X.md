![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)
# How to configure ___?

This page has some frequently asked configuration/customization how-to's listed. They are optional.

# How to configure the website to use different time format? (12h / 24h)

## Configuring time formats of the timestamps

- Change `Formatting.Dates` settings in the Plan config. See https://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html for pattern reference

## Configuring time formats of the graphs

- This feature is in development https://github.com/plan-player-analytics/Plan/issues/2781

### Specific graph

Add a new `dateTimeLabelFormats` to the graph's configuration options. (Note that xAxis section may also be needed)
```js
    xAxis: {
        dateTimeLabelFormats: {
            hour: '%H:%M',
            day: '%e. %b',
        },
    },
```
See https://api.highcharts.com/highcharts/xAxis.dateTimeLabelFormats for pattern reference

### All graphs

Add some configuration at the top of the graphs.js file
```js
Highcharts.setOptions({
    xAxis: {
        dateTimeLabelFormats: {
            hour: '%H:%M',
            day: '%e. %b',
        },
    }
});
```
See https://api.highcharts.com/highcharts/xAxis.dateTimeLabelFormats for pattern reference

# How to add more time buttons to graphs

- Use [Html Customization](https://github.com/plan-player-analytics/Plan/wiki/Html-Customization) to get customized `js/graphs.js` file.

Change the `buttons` sections in the file

```js
                        buttons: [{
				type: 'hour',
				count: 1,
				text: '1h'
			},{
				type: 'hour',
				count: 6,
				text: '6h'
			},{
				type: 'hour',
				count: 12,
				text: '12h'
			},{
				type: 'hour',
				count: 24,
				text: '24h'
			},{
				type: 'day',
				count: 7,
				text: '7d'
			},{
				type: 'month',
				count: 1,
				text: '30d'
			},{
				type: 'all',
				text: 'All'
			}]
```