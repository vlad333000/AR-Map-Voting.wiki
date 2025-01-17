# Setup

## 1. Setup server config

Do modifications listed below into your server config file.

### 1.1. Add Map Voting addon

Add addon GUID into `"mods"` parameter:

```json
{
    "modId": "61CE96A4BB024B4C",
    "name": "V30 Map Voting"
}
```

### 1.2. (Optional) Add dependencies

_If you do not do this, the server will automatically load and disable all dependencies._

Additionaly you can add GUIDs of dependencies into `"mods"` parameter:

```json
{
    "modId": "61DAA7B4B5025363",
    "name": "V30 Json"
}
```

### 1.3. Set scenario to voting

Set `"scenarioId"` parameter to `"{B88CC33A14B71FDC}Missions/V30_MapVoting_Mission.conf"`:

```json
"scenarioId": "{B88CC33A14B71FDC}Missions/V30_MapVoting_Mission.conf"
```

## 2. Create addon config

Create `config.json` file in `$profile:V30/MapVoting/config.json` (see [config fiel location page](https://github.com/vlad333000/AR-Map-Voting/wiki/Config#file-location))

## 3. Setup addon config

Setup config for your needs acording to [config description page](https://github.com/vlad333000/AR-Map-Voting/wiki/Config)

```json
{
    "list": [
        "#random",
        "{DAA03C6E6099D50F}Missions/24_CombatOps.conf",
        "{DFAC5FABD11F2390}Missions/26_CombatOpsEveron.conf"
    ]
}
```

## 4. (Optional) Setup server mission preview

Because Arma Reforger Server currently display in server browser only first scenario that runned on the server it is good to edit voting scenario mission header for your needs:

1. Download Arma Reforger Tools.
2. Create new addon.
    * Add "Map Voting" into dependencies of your addon.
3. Use "Override in 'YouProjectName'" option on `V30MapVoting/Missions/V30_MapVoting_Mission.conf` file.
4. Replace some properties with yours:
    * `Name`
    * `Author`
    * `Description`
    * `Details`
    * `Icon`
    * `Loading Screen`
    * `Preview Image`
    * `Game Mode`
5. Upload your addon into Reforger Workshop.
6. Add your addon into your server config.