# Explanation
- [About Meta and Default](https://github.com/gdr1461/GAdmin/wiki/Getting-Started#meta-and-default)

## SetPlayerServerRank `meta`
> [!WARNING]
> This method doesn't have any restrictions to the rank given to user.

Arguments: `player: Player`, `Rank: number` <br />
Updates player's rank to another.

```luau
API:SetPlayerServerRank(player, 4)
```

## GetPlayer `meta`
> [!CAUTION]
> This method is deprecated. Use `GlobalAPI:GetPlayer` instead.

Arguments: `Name: string` <br />
Returns player instance if player is found with gaven name.

```luau
local Player = API:GetPlayer("gdr")
print(Player) -- gdr1461account2
```

## GetPrefix `meta`
Arguments: `player: Player` <br />
Returns prefix of the player as a string.

```luau
local PlayerPrefix = API:GetPrefix(player)
print(PlayerPrefix) -- Default one is ';'.
```

## GetOwner `meta`
Arguments: `None` <br />
Returns userid of the game's owner.

```luau
local OwnerId = API:GetOwner()
print(OwnerId) -- Either UserId or GroupId.
```

## GetRank `meta`
Arguments: `RankName: string | RankNumber: number`, `AlwaysData: boolean` <br />
Will find rank with same Name / Number and: <br />
- Return rank data if Name is given;
- Return rank name if Number is given;
- Return rank data if AlwaysData is `true`;

```luau
--== Name Given ==--
local RankData = API:GetRank("Owner")
print(RankData)

--== Id Given ==--
local RankName = API:GetRank(5)
print(RankName) -- Owner

--== AlwaysData Is Specified ==--
local RankData = API:GetRank(5, true)
print(RankData)
```

## GetRankUsers `meta`
Arguments: `Rank: string` <br />
Will return users of the rank, that was directly written down in the `Settings/Ranks`.

```luau
local Users = API:GetRankUsers("Trusted")
print(Users) -- Example: {"gdr1461account2", ...}
```

## CheckUserRank `meta`
> [!NOTE]
> Must not be used, as this method is used to set player's rank on join.

Arguments: `player: Player` <br />
Refresh player's rank to the default.

## GetUserRank `meta`
Arguments: `player: Player | UserId` <br />
Returns player's rank number. (1 - 5)

```luau
--== Player Given ==--
local player = game.Players.gdr1461account2
local Rank = API:GetUserRank(player)

print(Rank) -- 5

--== UserId Given ==--
local Rank = API:GetUserRank(1556153247)

print(Rank) -- 5
```

## GetUserIdRank `meta`
> [!NOTE]
> Not recommended to use, `:GetUserRank` method have that functionality too.

Arguments: `UserId: number` <br />
Returns player's rank number from userid. Useful if player is offline.

```lua
local Rank = API:GetUserRank(1556153247)

print(Rank) -- 5
```

## GetStat `meta`
Arguments: `player: Player`, `Name: string` <br />
Returns player's statistic from leaderstats if it exists.

```luau
local Cash = API:GetStat(player, "Cash")
if not Cash then
  return end
end

Cash.Value = 5
```

## GetUserSettings `meta`
Arguments: `player: Player` <br />
Returns dictionary table, which contains: <br />
- `Prefix`: string,
- `DefaultKickMessage`: string,
- `DefaultBanMessage`: string.

```luau
local UserSettings = API:GetUserSettings(player)
print(UserSettings.Prefix)
```

## GetOrderedRanks `meta`
Arguments: `Ascending: boolean` <br />
Returns table of ranks without default, which contains:
- If `Ascending`, lowest to highest rank names;
- If not `Ascending`, highest to lowest rank names.

```luau
local Ranks = API:GetOrderedRanks()
print(Ranks)

--[[
  [Rank Id] = Commands.
  --=================== 
 
  [5] = {...},
  [4] = {...},
  ...

]]
```

## GetBanlist `meta`
Arguments: `None` <br />
Returns array table, which contains userids of banned players.

```luau
local UserIds = API:GetBanlist()
print(UserIds) -- Hopefully, nobody is banned. :D
```

## IsBanned `meta`
Arguments: `player: Player` <br />
Returns true if player is banned. <br />
Useless because `MainModule` kicks everyone who is banned using this method.

```luau
local IsBanned = API:IsBanned(1556153247)
if not IsBanned then
  return
end

print(`gdr1461account2 is banned!`)
```

## Ban `meta`
Arguments: `Caller: Player`, `UserId: number`, `Reason: string`, `Time: number` <br />
Bans player thru `UserId`. <br />
`Caller` is the player, that requested ban.

```luau
API:Ban(player, 1556153247)
```

## BanIP `meta`
Arguments: `Caller: Player`, `UserId: number`, `Reason: string`, `Time: number` <br />
Same as `:Ban()`, but bans player using `BanAsync`. <br />
Player won't be able to play the game even from alt accounts.

```luau
API:BanIP(player, 1556153247)
```

## UnBan `meta`
Arguments: `UserId: number` <br />
Unbans player. <br />
Works for undoing `:Ban()` and `:BanAPI()`.

```luau
API:UnBan(1556153247)
```

## PushMessage `meta`
> [!NOTE]
> Isn't recommended to use due of how not important this method is for regular users.

Arguments: `Data: { Topic: string, Arguments: array }` <br />
`Topic` must be one of these following: `Ban`, `RankUpdate`, `GlobalMessage`. <br />
`Arguments` must contain this for each topic: <br />
- `Ban` - `{ Time: number, Reason: string }`,
- `RankUpdate` - `UserId: number`, `Rank: number`,
- `GlobalMessage` - `Title: string`, `Message: string`.

## GetSignals `meta`
Arguments: `None` <br />
Returns `Signals` module.

```luau
local Signals = API:GetSignals()
Signals:FireAll("Framework", "Notify", "Notify", "Hello, world!")
```

## GetRanks `meta`
> [!NOTE]
> Mainly used by client thru `Signals:Fire("GetData", "API", "GetRanks")`.

Arguments: `None` <br />
Returns `Settings.Ranks`.

## GetServerRanks `meta`
Arguments: `None` <br />
Returns dictionary table, which contains:
- `UserId` as a key;
- `Rank Number` as a value;

```luau
local UserIds = API:GetServerRanks()
print(UserIds)
--[[

  Example:
    [1556153247] = 5

]]
```

## GetPlayerRanks `meta`
Arguments: `None` <br />
Returns dictionary table, which contains:
- `UserId` as a key;
- `{ Global: RankNumber, Server: RankNumber }` as a value. <br />
`Global` - Global rank of the user. <br />
`Server` - Server rank of the user.

```luau
local UserIds = API:GetPlayerRanks()
print(UserIds)
--[[

  Example:
    [1556153247] = {
      Global = 0,
      Server = 5,
    }

]]
```

## ClientCall `default`
> [!NOTE]
> Mainly used for `Signals:Fire("GetData", "API", ...)` on the client.

Argument: `player: Player`, `Action: string`, `Variables: ...` <br />
- `Action` is a name of the method to call;
- `Variables` is a variables that this method is need.