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
    "time": false,
    "thresholdTime": 10,
    "thresholdCount": 1,
    "list": [
        "#random",
        "{DAA03C6E6099D50F}Missions/24_CombatOps.conf",
        "{DFAC5FABD11F2390}Missions/26_CombatOpsEveron.conf"
    ],
    "giveVoteAbility": "all"
}
```

## Parameters

### mode

Defines how the list of scenarios available for voting will be formed.

```json
"mode": "whitelist"
```

Type: `string`

Default: `"whitelist"`

Avaiable options:

* `"whitelist"` - only scenarios defined in `"list"` parameter will be avaible for voting.

### count

Limit number of avaible scenarios for voting after list has been defined acording to mode. Scenarios will be randomly excluded from list until it is reach defined limit. If defined should be greater than 1.

```json
"count": 3
```

Type: `integer` or `null`

Default: `null`

### countPreserveRandom

If set to `true` than `#random` option will never be removed (if presened) when applying `count` parameter, otherwise it can be randomly excluded.

```json
"countPreserveRandom": true
```

Type: `boolean`

Default: `true`

### giveVoteAbility

Defines who will be given the ability to vote for the scenario. For manual adding ability to player use `V30_MapVoting_GameModeComponent.GivePlayerVoteAbility(playerId)` function.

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

### `skipRepeats`

