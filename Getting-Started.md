# First time here
If you are first time here, we recommend you to view [GAdmin Github](https://github.com/gdr1461/GAdmin) page and read text below.
<br /><br />
<br /><br />
# Meta and Default
- Seen `meta` and `default` signs in `functions` in documentation? It's actually really easy to understand them:

## `meta`
Indicates that function needs to be called using `colon`. (Example: `API:GetBanlist()`).

## `default`
Indicates that function needs to be called using `dot`. (Example: `DataStoreLoader.Load()`).
<br /><br />
# Addons
- Main way of making your own addons for the GAdmin.
- List of objects inside of `GAdminLoader/Addons`:

## Objects `Folder` `Server`
- All of the objects that will be put inside of this folder will be put inside of `GAdminLoader/MainModule/Objects`, from where it has easy access to objects in it.

## Calls `Module` `Server`
- Array table, which contains functions. <br />
- Functions inside of it has one argument: `Player`. <br />

Recommended to read `Calls/INFO`.

## TopBars `Module` `Client`
- Dictionary table, which contains functions. <br />
- Functions needs to have unique key, or else, they will overwrite each other. <br />
- Feel free to add any `local` variables.

Example of `TopBars function`:
```luau
TopBars.UniqueName = function()
  local NewBar = Icon.new()
  NewBar:SetLeft()
  NewBar:setName("Shop")
  NewBar:bindToggleKey(Enum.KeyCode.K)

  NewBar.selected:Connect(function()
    player:Kick()
  end)
end
```

## ServerCommands `Module` `Server`
- Recommended to view `ServerCommands/INFO` first.
- Array table, which contains [ServerCommand Layouts](https://github.com/gdr1461/GAdmin/wiki/Documentation#servercommand-layout-table-dictionary).
- After GAdmin's configuration, will be placed inside of `MainModule/Commands`, and then every [ServerCommand Layout](https://github.com/gdr1461/GAdmin/wiki/Documentation#servercommand-layout-table-dictionary) from `ServerCommands` will be repositioned directly into `MainModule/Commands`.

## ClientCommands `Module` `Client`
- Recommended to view `ClientCommands/INFO` first.
- Dictionary table, which contains commands.
- Commands needs to have: **key** (name of the command, won't work if spelled wrong.) and a **function** (of the key).
- For client commands to work, it is recommended to see [ServerCommand Layouts](https://github.com/gdr1461/GAdmin/wiki/Documentation#servercommand-layout-table-dictionary) and [ClientCommand Layouts](https://github.com/gdr1461/GAdmin/wiki/Documentation#clientcommand-layout-key--value-dictionary).
<br /><br />
<br /><br />
# MainModule
- Module, where all of the GAdmin's system are located at.
- To get it from a different script, you can use `_G.GAdmin`, however, it is needs to be `required`.
- Get Server API with `MainModule:GetAPI()`.

Isn't recommended to change anything in any of the systems.
<br /><br />
<br /><br />
# Settings
- Change settings however you like.
- Some of the settings can be removed entirely, but not all settings support this feature.
<br /><br />
<br /><br />
# SystemTypes
- A module, which contains every type that you need to make your own addon.

# Recommendation
- After reading all of this, we recommend you to view **Documentation** [here](https://github.com/gdr1461/GAdmin/wiki/Documentation).