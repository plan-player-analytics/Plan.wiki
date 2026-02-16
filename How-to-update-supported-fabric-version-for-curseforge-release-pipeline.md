![Plan Header](https://raw.githubusercontent.com/plan-player-analytics/drawio-diagrams-storage/master/image/header/main-header-Plan.jpg)

Get the versions from
```url
https://minecraft.curseforge.com/api/game/versions?token=yourAPIKeyHere
```
The list is huge so Ctrl-F is your friend.

Example: 1.21 is `77784`

Since there can be multiple identical versions (eg. 1.18.1) for different platforms, each "version" also has a version type ID (that's the xxx: part in the workflow) that can be found from 
```url
https://minecraft.curseforge.com/api/game/version-types?token=yourAPIKeyHere
```
Basically, you first look at version-types for the correct type ID for the major version you're looking for, and then Ctrl-F for that ID in the versions endpoint to find the available slugs for that version.

Example: `77784:1.21.9,77784:1.21.10,77784:1.21.11`

Update the game version list on the workflow https://github.com/plan-player-analytics/Plan/blob/master/.github/workflows/curseforge-upload.yml (There are 2 copies of the list)