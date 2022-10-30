![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)
# Migration guide from Version 4.x.x to Version 5

The new version comes with a fully redesigned interface. This page details steps to take to ensure compatibility.

Most configurations work out of the box - Please note that 5.0 is **backwards incompatible** with 4.9.4 or older.

## Steps to do before the update

- Remove old [Html Customization](https://github.com/plan-player-analytics/Plan/wiki/Html-Customization) files from `/plugins/Plan/web` or `/config/Plan/web`. The old web files are not compatible with the redesign. (Customizing the new files is still possible)
- Remove `theme.yml` or lines with `DefaultColor`, `FontStyleSheet` & `FontFamily`
- Update the plugin as usual by replacing the jar and restarting the server.

## Steps to do after the update

- (Networks) Bukkit or Sponge servers automatically disable their Webserver if a Bungee/Velocity is detected in the database (They are no longer needed). Close the unused ports in your firewall if necessary.
- Activity Index playtime threshold should be adjusted due to drastic change in the formula for the heuristic.

> ### Changed Activity Index formula
>
> Activity index formula was rewritten to be easier to explain and understand.
> It is based on playtime per week for last 3 weeks, where the threshold value in the config affects the activity index.
>
> Here is an image of the curve where y is the activity index and x is playtime per week divided by threshold.
>
> ![image](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/activity-index-plot.png)
>
> - If someone plays as much as threshold every week, they are given activity index ~3
> - Very active is ~2x the threshold
> - The index approaches 5 indefinitely.
> - Only non-afk playtime is taken into account
>
> The index is average of the formula for last 3 weeks (each week considered separately).
> See [code for the calculation](https://github.com/plan-player-analytics/Plan/blob/master/Plan/common/src/main/java/com/djrapitops/plan/delivery/domain/mutators/ActivityIndex.java#L116)

## Features that have moved

Some features have been moved to a different location on the interface. This section lists things you might be looking for

### Player numbers

![Player numbers](https://user-images.githubusercontent.com/24460436/63605650-0ee46380-c5d7-11e9-875d-993954e1c4fb.png)

Player numbers at the top of the page have been moved to `Server Overview` > `Server as Numbers` and `Online Activity` > `Overview` and `Server Overview` > `Week Comparison`

### Recent Logins List

![Recent Login list](https://user-images.githubusercontent.com/24460436/63605651-0ee46380-c5d7-11e9-9bbd-23391923cf2a.jpg)

The Recent login list makes way for Week Comparison. You can see the recently logged (& registered) players at `Online Activity` > `Sessions` > `Most Recent Sessions`

### Health - Regular Player changes

![Health - Regular Playres](https://user-images.githubusercontent.com/24460436/63605647-0e4bcd00-c5d7-11e9-9858-34bdaf244dba.jpg)

Changes to regular players and their activity can be seen under `Playerbase` > `Overview` > `Trends for 30 days`

### Health - Downtime

![Health - Downtime](https://user-images.githubusercontent.com/24460436/63605646-0e4bcd00-c5d7-11e9-96d6-dfe004988fad.jpg)

Server downtime can be found under `Performance` > `Performance as Numbers`

### Unique Players Graph

![Unique Players Graph](https://user-images.githubusercontent.com/24460436/63605652-0ee46380-c5d7-11e9-8e63-c153cee97961.jpg)

The Graph has been renamed and can be found under `Online Activity` > `Overview` > `Day by Day`

### Player - Register & Last Seen

![Player - Registered](https://user-images.githubusercontent.com/24460436/63605648-0ee46380-c5d7-11e9-96fd-8b7ff41ee664.jpg)

Registered & Last seen have been moved to the bottom of the Player information card

## Features that have been removed

Some features have been removed after consideration.

- **Command Usage** tab was removed due to difficulty of usage after 30 days
- **Partially anonymized IPs** have been removed because they were of little use on their own
- **Server Health Index** heuristic was removed due to inaccuracy as well as oversimplification
- **PluginData** support was removed due to removal of server<->proxy connections
- **`/server/raw`** end point was removed due to the json file being too large for use (~300Mb)