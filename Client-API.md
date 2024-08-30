# Explanation
- [About Meta and Default](https://github.com/gdr1461/GAdmin/wiki/Getting-Started#meta-and-default)

# Client API `Module` `Client`
API, that can be used only on the client. <br />
You can get API in your own script with [Framework]():
```luau
repeat task.wait() until _G.GFramework
local Framework = require(_G.GFramework)
local API = Framework:GetAPI()
```

`Client API` has many useful methods: <br />
## ConvertUDim `meta`
Arguments: `Mode: "Scale" | "Offset"`, `Udim: UDim2`. <br />
Converts Offset to Scale and Scale to Offset.

## GetFrameMousePosition `meta`
Arguments: `Gui: ScreenGui`, `Frame: GuiObject`, `Offset: {X: number, Y: number}?`. <br />
Returns `UDim2` of mouse position.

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

## CreateHoverInfo `meta`
Arguments: `Object: GuiObject`, `Text: string`. <br />
Creates hover instance. If mouse will be hovered on `Object`, info will be displayed. <br />
Returns `HoverData`.

## GetMarkdown `meta`
Arguments: `Button: TextButton`. <br />
Returns `MarkdownData`.

## CreateMarkdown `meta`
Arguments: `Button: TextButton`, `OnActivated: function(State: boolean)`, `Info: string?`. <br />
Creates markdown from `Button`. <br />
Returns `MarkdownData`.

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