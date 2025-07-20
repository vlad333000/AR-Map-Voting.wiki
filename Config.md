# Config

## File location

Config for this addon must be placed at:

```
$profile:V30/MapVoting/config.json
```

For example:

```
C:\Users\Vlad\Documents\My Games\ArmaReforger\profile\V30\MapVoting\config.json
```

## Example

```json
{
    "list": [
        "#random",
        "{DAA03C6E6099D50F}Missions/24_CombatOps.conf",
        "{DFAC5FABD11F2390}Missions/26_CombatOpsEveron.conf"
    ]
}
```

## Parameters


### `count`

Limit number of avaible scenarios for voting after list has been defined acording to mode. Scenarios will be randomly excluded from list until it is reach defined limit. If defined should be greater than 1.

```json
"count": 3
```

Type: `integer` or `null`

Default: `null`

### `countPreserveRandom`

If set to `true` than `#random` option will never be removed (if presened) when applying `count` parameter, otherwise it can be randomly excluded.

```json
"countPreserveRandom": true
```

Type: `boolean`

Default: `true`

### `giveVoteAbility`

Defines who will be given the ability to vote for the scenario.

```json
"giveVoteAbility": "game_masters"
```

Type: `string`

Default: `"all"`

Avaiable options:

* `"administrators"` - players with administrator role.
* `"session_administrators"` - players with session_administrators role or above.
* `"game_masters"` - players with session_administrators role or above and game masters.
* `"all"` - all players can vote.
* `"none"` - automatically giving vote ability is disabled, you should do this manually from scripts.

For manual adding ability to player use `V30_MapVoting_GameModeComponent.GivePlayerVoteAbility(playerId)` function.

### `list`

Defines list of scenarios for some modes.

```json
"list": [ "{DAA03C6E6099D50F}Missions/24_CombatOps.conf", "{DFAC5FABD11F2390}Missions/26_CombatOpsEveron.conf" ]
```

Type: `array` of `scenario` (see [below](https://github.com/vlad333000/AR-Map-Voting/wiki/Config#scenarios))

Default: `[]`

#### whitelist

Only scenarios specified in this list will be avaiable for voting.

### `mode`

Defines how the list of scenarios available for voting will be formed.

```json
"mode": "whitelist"
```

Type: `string`

Default: `"whitelist"`

Avaiable options:

* `"whitelist"` - only scenarios defined in `"list"` parameter will be avaible for voting.

### `skipRepeats`

Skip scenario that has been voted last time.

```json
"skipRepeats": true
```

Type: `boolean`

Default: `false`

Last voted scenario is saved in `$profile:V30/MapVoting/last.json`.
For `whitelist` mode it is 0-based index of scenario in `"list"` parameter, except `#random` option.

### `thresholdCount`

Minimum number of players to apply threshold time.

```json
"thresholdCount": 1
```

Type: `boolean` or `integer`

#### `boolean`

If set to `true` then value defined in voting scenario will be used (Default: `1`), otherwise this condition will not count.

```json
"thresholdCount": false
```

#### `integer`

Number of player that should voted to apply threshold time.

```json
"thresholdCount": 2
```

### `thresholdPercentage`

Percentage of player that should voted to apply threshold time.

```json
"thresholdPercentage": 100.0
```

Type: `boolean` or `number`

Default: `true`

#### `boolean`

If set to `true` then value defined in voting scenario will be used (Default: `50%`), otherwise this condition will not count.

```json
"thresholdPercentage": false
```

#### `number`

Percentage value from `0.0` to `100.0`.

```json
"thresholdPercentage": 30.0
```

### `thresholdTime`

Additional time limit that applies if conditions defined by `thresholdPercentage` or `thresholdCount` are meet.
Time defined by `time` parameter is continue to count, lower of both will be used.
If at some point condition will not meet then this addition time limit is no more applies and time returns to defined by `time` option.

```json
"thresholdTime": 60
```

Type: `boolean` or `number`

Default: `true`

#### `boolean`

If set to `true` then value defined in voting scenario will be used (Default: 30), otherwise it will be completely disabled.

```json
"thresholdTime": false
```

#### `number`

Time in seconds.

```json
"thresholdTime": 10
```

### `time`

Defines total time for voting.

```json
"time": 300
```

Type: `number` or `boolean`

Default: `true`

#### `boolean`

If set to `true` then time defined in voting scenario will be used (Default: 5 minutes), otherwise no time limit is applying.

```json
"time": false
```

#### `number`

Time in seconds.

```json
"time": 60
```

### `runMethod`

Defines method to run voted scenario.

```json
"runMethod": "RequestScenarioChangeTransition"
```

Type: `string`

Default: `RequestScenarioChangeTransition`

Avaialbe options:

*. `"RequestScenarioChangeTransition"` - using vanilas `GameTransitions.RequestScenarioChangeTransition` method, don't require server to be restarted (Prefered, but currently generate `JIP_ERROR`)
*. `"Podval"` - method used for Podval Community servers
*. `"ScriptedRestart"` - voted scenario will be written into `"$profile:V30/MapVoting/voted.json"` file and game will be closed, so any external sript after exit from game executable can restart server with new config file with new scenario. (Example of these script can be found in [External folder](https://github.com/vlad333000/AR-Map-Voting/tree/main/External))

## Scenarios

### Random

Randomly selects one of the remaining scenarios.

```json
"#random"
```

### Mission header

Specify scenario by it's header.

```json
"{C41618FD18E9D714}Missions/23_Campaign_Arland.conf"
```

## Complete example

```json
{
    "count": 3,
    "countPreserveRandom": true,
    "giveVoteAbility": "all",
    "mode": "whitelist",
    "skipRepeats": true,
    "thresholdCount": 1,
    "thresholdPercentage": 0.50,
    "thresholdTime": 10,
    "list": [
        "#random",
        "{C41618FD18E9D714}Missions/23_Campaign_Arland.conf",
        "{28802845ADA64D52}Missions/23_Campaign_SWCoast.conf",
        "{C700DB41F0C546E1}Missions/23_Campaign_NorthCentral.conf",
        "{ECC61978EDCC2B5A}Missions/23_Campaign.conf"
    ],
    "time": false
}
```
