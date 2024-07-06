# First time here
We recommend you to first visit [Getting Started](https://github.com/gdr1461/GAdmin/wiki/Getting-Started), before getting deeper into the logic.
<br /><br />
# ServerCommand Layout `table` `Dictionary`
- **ServerCommand Layout** is the important thing to make **Custom Command**.
- Default ServerCommand Layout:
```luau
{
  Command: string = "Name",
  RequiredRank: number = 0,
  Alias: array = {"Name2", "SecondName"},
  
  UppercaseMatters: bool = false,
  Loop: bool = false,
  
  Client: bool = false,
  ClientOnly: bool = false,
  CallerClient: bool = false,
  
  Arguments: array = {"Player;", "number;"},
  References: array = {"Player", "Studs"},
  ArgPermissions: array = {4},
  
  UnDo: (Caller, Arguments) = ...,
  Function: (Caller, Arguments) = ...,
  PreFunction: (Caller, Arguments) = ...,
}
```

Explanation of every thing inside of the Layout:
## Command `string`
Main name of the command which will show up in the **Panel Commands Section**.

## RequiredRank `number`
Required rank to use the command.

## Alias `Array`
Secondary names of the command that player can use.

## UppercaseMatter `boolean`
Determines if Parser will care of incorrectly spelled case or not.

## Loop `boolean`
Determines if the command will run again after player's death or not.

## Client `boolean`
Returns command to the client. Mostly useless.

## ClientOnly `boolean`
Determines if the command is located at the `ClientCommands` and has [ClientCommand Layout](https://github.com/gdr1461/GAdmin/wiki/Documentation#clientcommand-layout-key--value-dictionary).

## CallerClient `boolean`
Determines if the command will run only on caller's computer. <br />
If false and `Argument[1]` is a `Player`, will run on this player's computer.

## Arguments `array`
Arguments of the command. <br />
Will give `Arguments` as an array as a second argument in `UnDo`, `Function`, `PreFunction` functions. <br />
See more about arguments [here](https://github.com/gdr1461/GAdmin/wiki/Documentation#arguments-string).

## References `array`
Will replace argument's name into the one, located here. <br />
All of the names needs to be positioned right as in the `Arguments` array.

## ArgPermissions `array`
Sets rank for usage of the argument. <br />
All of the numbers needs to be positioned right as in the `Arguments` array.

## UnDo `function`
Arguments: `Caller: Player`, `Arguments: array`. <br />
If `ClientOnly` is set to true, leave this method as `boolean`. <br />
Main method of undoing the command. <br />
If `Loop` is true, command will stop rerunning after undo.

## Function `function`
Arguments: `Caller: Player`, `Arguments: array`. <br />
If `ClientOnly` is set to true, leave this method as `nil`. <br />
Main function of the command.

## PreFunction `function`
Argument: `Caller: Player` `Arguments: array`. <br />
If `ClientOnly` is set to true, leave this method as `nil`. Client command doesn't have `PreFunction`. <br />
Will run before command's **main function**. <br />
Before running, `Main Function` will wait for `PreFunction` end.
<br /><br /><br /><br />
# ClientCommand Layout `Key & Value` `Dictionary`
- **ClientCommand Layout** is the important thing to make **Custom Command** on a client.
- Needs to have `ServerCommand Layout` on the server.
- Default ClientCommand Layout:
```luau
ClientCommands.CommandName = function(Caller, Arguments)
  -- YOUR CODE HERE.
end

ClientCommands.UnCommandName = function(Caller, Arguments)
  -- YOUR CODE HERE.
end
```

Explanation of the layout:
## CommandName `string`
Name of the command's function. <br />
Needs to be identical to the `ServerCommand Layout`'s command name.

## Function `function`
Argument: `Caller: Player`, `Arguments: array`. <br />
`MainFunction` of the command like in the `ServerCommand Layout`, but changes will be seen only for the client.

## UnCommandName `string`
UnDo of the command. <br />
If your function has `UnDo`, you **must** have name of the function like this: `Un{NAME}`. (`Un` must be the prefix.) <br />
If `UnDo` set to `false` on the `ServerCommand Layout`, no need to have it here.

## UnDo function `function`
Argument: `Caller: Player`, `Arguments: array`. <br />
If `UnDo` set to `false` on the `ServerCommand Layout`, no need to have it here. <br />
`UnDo` function of the command like in the `ServerCommand Layout`, but changes will be seen only for the client.
<br /><br /><br /><br />
# Arguments `string`
An array, that will be second argument for the `UnDo`, `Function` and `PreFunction` of the command. Arguments will be placed order exactly like you placed them in the `ServerCommand Layout` `Arguments` table. <br />
Needs to have [Argument Types](https://github.com/gdr1461/GAdmin/wiki/Documentation#argument-types-symbol) to work properly. <br />
On the moment there's 7 arguments. <br />
Here's what they return in an array:

## Player `Player`
Returns `Player` instance.

## Tool `Object`
Returns `Tool` instance.

## Rank `number`
Returns rank id. (`Rank Id` - number from `1` to `5`.)

## Object `Object`
Returns descendant of the workspace.

## Stat `string`
Returns name of the statistic in the player's leaderstats. <br />
Due to limitations, we can only give a name of statistic, and not the object. <br />
Use this to get statistic:
```luau
local Statistic = player:FindFirstChild(StatName, true)
```

## number `number`
Returns number. <br />
If nil, will be set to `0`.

## string `string`
Returns string. <br />
If nil, will be set to empty string.
<br /><br /><br /><br />
# Argument Types `Symbol`
`Argument Type` is a symbol, placed after an argument. <br />
Example:
```luau
"Player;"
"Player@"
"Player!"
...etc.
```

## 1. `;`
Default argument.

## 2. `!`
Only works with `Player` argument. <br />
Determines if player needs to be online or not.

## 3. `?`
Determines if argument is optional or not. <br />
Arguments as `Tool`, `Rank`, `Object`, `Stat` will return `nil` if set to `true`.

## 4. `@`
Only works with `Player` argument. <br />
Player is an optional argument, but if given, player needs to be online.

## 5. `#`
Only works with `string` argument. <br />
Filters the string, using `TextService`. <br />
If filtering failed, will return `[Unable to filter]` as a string.

## 6. `+`
Only works with `Rank` argument. <br />
Rank can't be higher or equal to **player**'s rank.

## 7. `:`
Only works with `Object` argument. <br />
Object must be certain class. <br />
Example:
```lua
"Object:Folder"
"Object:Part"
```

## 8. "|"
one argument can be multiple arguments and types. <br />
Example:
```lua
"string#|number;"
"Stat?|Tool;"
```
<br /><br /><br /><br />
# Parser `Module` `Server`
If you ever wanted to run a command in your own script, `:GetParser()` method will help you. <br />
`:GetParser()` method is located at [MainModule](https://github.com/gdr1461/GAdmin/wiki/Getting-Started#mainmodule) of the `GAdmin`. <br /><br />
Example:
```luau
task.wait(.5)
local GAdmin = require(_G.GAdmin)
local Parser = GAdmin:GetParser()
```
You need to use `task.wait()` in the start for `GAdmin` to appear in the [_G](https://create.roblox.com/docs/reference/engine/globals/LuaGlobals#_G). <br />
But how to actually use `Parser`?<br /><br />
Main method of Parser is `:TriggerCommand(Caller, Command, Arguments)`. <br />
But `Player` is the first argument, so you need to use method `:RunOnComplete()` of `MainModule`:
```luau
task.wait(.5)
local GAdmin = require(_G.GAdmin)
local Parser = GAdmin:GetParser()

GAdmin:RunOnComplete(function()
	for i, player in ipairs(game.Players:GetPlayers()) do
		Parser:TriggerCommand(player, "about", {player})
	end
end)
```
`RunOnComplete` method runs **after** GAdmin has been fully configurated. <br />

[About Meta](https://github.com/gdr1461/GAdmin/wiki/Getting-Started#meta-and-default) <br />
## TriggerCommand `meta`
Arguments: `Caller: Player`, `Command: string`, `Arguments: array`. <br />
Arguments is an array table, which must contain arguments that was written in [ServerCommand Layout](https://github.com/gdr1461/GAdmin/wiki/Documentation#servercommand-layout-table-dictionary). <br />
If you don't actually want to type arguments yourself, use method `:Parse()` of Parser.

## ParseMessage `meta` `Deprecated`
It's `Deprecated` because it can identify `string` argument as another command. Use `:Parse()` instead. <br /> <br />
Arguments: `Caller: Player`, `Message: string`, `NoPrefix: boolean`. <br />
`Message` - String of commands and arguments. Example: `;kill me ;view me ;god me`. <br />
`NoPrefix` - If set to `true`, you can type commands in `Message` without prefixes. (Example: `kill me view me god me`) <br /> <br />
Returns `MessageData` type, that can be used in `:TriggerCommands()` method of Parser:
```luau
local MessageData = Parser:ParseMessage(Caller, "fly", true)
Parser:TriggerCommands(Caller, MessageData)
```

## Parse `meta`
Arguments: `Caller: Player`, `Message: string`, `IgnoreCustomPrefix: boolean`. <br />
`Message` - String of commands and arguments. Example: `;kill me ;view me ;god me`. <br />
`IgnoreCustomPrefix` - Automaticly sets prefix in the message to default prefix (`Settings.DefaultPrefix`). <br /> <br />
Returns `MessageData` type, that can be used in `:TriggerCommands()` method of Parser:
```luau
local MessageData = Parser:Parse(Caller, ";fly", true)
Parser:TriggerCommands(Caller, MessageData)
```

## TriggerCommands `meta`
Arguments: `Caller: Player`, `Data: MessageData`. <br />
Used to trigger one command, or multiple of them.
<br /><br /><br /><br />
# Framework `Module` `Client`
`Framework` - main module on the client, which contains all of the important for `GAdmin Panel` methods. <br />
You can get Framework in your own LocalScript with [_G](https://create.roblox.com/docs/reference/engine/globals/LuaGlobals#_G):
```luau
repeat task.wait() until _G.GFramework
local Framework = require(_G.GFramework)
```
<br /><br /><br /><br />
# Client API `Module` `Client`
API, that can be used only on the client. <br />
You can get API in your own script with [Framework]():
```luau
repeat task.wait() until _G.GFramework
local Framework = require(_G.GFramework)
local API = Framework:GetAPI()
```

`Client API` has many useful methods: <br />
## GetTopBar `meta`
Arguments: `None`. <br />
Returns [TopBar Reference](https://github.com/gdr1461/GAdmin/wiki/Instances#topbar-reference-client), yields until it is created.

## TopBarEnabled `meta`
Arguments: `Enabled: boolean`. <br />
Enables/disabled [TopBar Reference](https://github.com/gdr1461/GAdmin/wiki/Instances#topbar-reference-client).

## Notify `meta`
Arguments: `Type: "Warn" | "Error" | "Notify"`, `Text: string`, `Timer: number`, `OnInteract: function`. <br />
Creates [Notify Instance](https://github.com/gdr1461/GAdmin/wiki/Instances#notify-instance-client). <br /> <br />
`Type` - Sound of notification. <br />
`Text` - Text of notification. <br />
`Timer` - Number of seconds notification will live. <br />
`OnInteract` - If specified, will make [Notify Instance](https://github.com/gdr1461/GAdmin/wiki/Instances#notify-instance-client) clickable.

## CreateWindow `meta`
Arguments: `Title: string`, `Data: Dictionary`. <br />
Creates [Window Instance](https://github.com/gdr1461/GAdmin/wiki/Instances#window-instance-client). <br /> <br />
`Title` - Name of the `Window Instance`. <br />
`Data` - [WindowData](https://github.com/gdr1461/GAdmin/wiki/Instances#windowdata-table).

## CreateInputWindow `meta`
Arguments: `Title: string`, `Data: Dictionary`. <br />
Creates [Input Window Instance](https://github.com/gdr1461/GAdmin/wiki/Instances#input-window-instance-client). <br /> <br />
`Title` - Name of the `Input Window Instance`. <br />
`Data` - [InputWindowData](https://github.com/gdr1461/GAdmin/wiki/Instances#inputwindowdata-table).

## CloseWindow `meta`
Arguments: `Title: string`. <br />
Closes windows with the same titles.

## Clear `meta`
Arguments: `None`. <br />
Clears all of the windows.