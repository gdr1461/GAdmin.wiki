# Explanation
- [About Meta and Default](https://github.com/gdr1461/GAdmin/wiki/Getting-Started#meta-and-default)

## GetPlayer `meta`
Arguments: `Name: string` <br />
Returns player instance if player is found with gaven name.

## GetPrefix `meta`
Arguments: `player: Player` <br />
Returns prefix of the player as a string.

## GetOwner `meta`
Arguments: `None` <br />
Returns userid of the game's owner.

## GetRank `meta`
Arguments: `RankName: string | RankNumber: number`, `AlwaysData: boolean` <br />
Will find rank with same Name / Number and: <br />
- Return rank data if Name is given;
- Return rank name if Number is given;
- Return rank data if AlwaysData is `true`;

## GetRankUsers `meta`
Arguments: `Rank: string` <br />
Will return users of the rank, that was directly written down in the `Settings/Ranks`.

## CheckUserRank `meta`
Arguments: `player: Player` <br />
Refresh player's rank to the default. Must not be used, as this method is used to set player's rank on join.

## GetUserRank `meta`
Arguments: `player: Player` <br />
Returns player's rank number. (1 - 5)

## GetUserIdRank `meta`
Arguments: `UserId: number` <br />
Returns player's rank number from userid. Useful if player is offline.

## GetStat `meta`
Arguments: `player: Player`, `Name: string` <br />
Returns player's statistic from leaderstats if it exists.

## GetUserSettings `meta`
Arguments: `player: Player` <br />
Returns dictionary table, which contains: <br />
- `Prefix`: string,
- `DefaultKickMessage`: string,
- `DefaultBanMessage`: string.

## GetOrderedRanks `meta`
Arguments: `Ascending: boolean` <br />
Returns table of ranks without default, which contains:
- If `Ascending`, lowest to highest rank names;
- If not `Ascending`, highest to lowest rank names.

## GetBanlist `meta`
Arguments: `None` <br />
Returns array table, which contains userids of banned players.

## IsBanned `meta`
Arguments: `player: Player` <br />
Returns true if player is banned. <br />
Useless because `MainModule` kicks everyone who is banned using this method.

## Ban `meta`
Arguments: `Caller: Player`, `UserId: number`, `Reason: string`, `Time: number` <br />
Bans player thru `UserId`. <br />
`Caller` is the player, that requested ban.

## BanIP `meta`
Arguments: `Caller: Player`, `UserId: number`, `Reason: string`, `Time: number` <br />
Same as `:Ban()`, but bans player using `BanAsync`. <br />
Player won't be able to play the game even from alt accounts.

## UnBan `meta`
Arguments: `UserId: number` <br />
Unbans player. <br />
Works for undoing `:Ban()` and `:BanAPI()`.

## PushMessage `meta`
Arguments: `Data: { Topic: string, Arguments: array }` <br />
`Topic` must be one of these following: `Ban`, `RankUpdate`, `GlobalMessage`. <br />
`Arguments` must contain this for each topic: <br />
- `Ban` - `{ Time: number, Reason: string }`,
- `RankUpdate` - `UserId: number`, `Rank: number`,
- `GlobalMessage` - `Title: string`, `Message: string`.

## GetSignals `meta`
Arguments: `None` <br />
Returns `Signals` module.

## GetRanks `meta`
Arguments: `None` <br />
Returns `Settings.Ranks`. Mainly used by client thru `Signals:Fire("GetData", "API", "GetRanks")`.

## GetServerRanks `meta`
Arguments: `None` <br />
Returns dictionary table, which contains:
- `UserId` as a key;
- `Rank Number` as a value;

## GetPlayerRanks `meta`
Arguments: `None` <br />
Returns dictionary table, which contains:
- `UserId` as a key;
- `{ Global: RankNumber, Server: RankNumber }` as a value. <br />
`Global` - Global rank of the user. <br />
`Server` - Server rank of the user.

## ClientCall `default`
Argument: `player: Player`, `Action: string`, `Variables: ...` <br />
Mainly used for `Signals:Fire("GetData", "API", ...)` on the client. <br />
- `Action` is a name of the method to call;
- `Variables` is a variables that this method is need.