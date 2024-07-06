# First time here
We recommend you to first visit [Getting Started](https://github.com/gdr1461/GAdmin/wiki/Getting-Started), before getting deeper into the logic.
<br /><br />

# Notify Instance `Client`
Notification of `GAdmin`. <br />
![image](https://github.com/gdr1461/GAdmin/assets/114087549/450c15a8-a78b-44d0-b346-de9e5cba193a)

## OnInteract `meta`
Arguments: `Function: function()`. <br />
Sets function that will be triggered when noticiation being pressed on.

## Highlight `meta`
Arguments: `State: boolean`. <br />
Highlights text of the notification.

## DisconnectAll `meta`
Arguments: `None`. <br />
Disconnects all of the connections.

## Exit `meta`
Arguments: `None`. <br />
Moves outside of the screen and then getting removed.

## Remove `meta`
Arguments: `None`. <br />
Removes notification without animation.
<br /><br /><br /><br />
# Window Instance `Client`
Window on the screen. <br />
![image](https://github.com/gdr1461/GAdmin/assets/114087549/054b37c8-ef73-4bc1-8edd-c24b59d91807)

## WindowFunctions `table`
Table of functions, that is given to every `WindowData` function as a first argument. Example: `OnClicked` function. <br /> <br />
`Frame` - Frame of the window. <br />
`Remove()` - Removes window. <br />
`GetState()` - Returns current state of the button. <br />
`ChangeState(Boolean)` - Changes state of the button. <br />
`NextMovement(Keys, Speed, DeltaTime)` - Returns CFrame. Not recommended to use.

## WindowData `table`
Table of settings, given to `Window`. <br /> <br />
`Size: "Small" | "Normal"  | "Big" | "Giant"` - Size of the window. <br />
`ButtonOn: string` - Default text of the button when it is enabled. <br />
`ButtonOff: string` - Default text of the button when it is disabled. <br />
`OnRemove: (Data: WindowFunctions)` - Called whenever window is getting removed. <br />
`OnClicked: (Data: WindowFunctions, State: boolean)` - Called whenever button is clicked. <br />
`Inputs` - Array list `InputData`. <br />
`UserInputService` - Array list of functions, that is called whenever user input is received. (Function arguments: `(Data: WindowFunctions, Began: boolean, InputKey: KeyCode, InputType: UserInputType)`)

## InputData `table` `Dictionary`
Creates `TextBox` for the Window. <br /> <br />
`DefaultInput: string` - Default text, written in the textbox. <br />
`Name: string` - Title of the textbox. <br />
`OnChange: (Data: WindowFunctions, Input: string)` - Function, that is called whenever user leaves from textbox.
<br /><br /><br /><br />
# Input Window Instance `Client`
Just like `Window Instance`, but can only have one textbox. <br />
![image](https://github.com/gdr1461/GAdmin/assets/114087549/174d79b6-1b46-4d28-b3c0-de6f7278ecd2)

## WindowFunctions `table`
Table of functions, that is given to every `WindowData` function as a first argument. Example: `OnClicked` function. <br /> <br />
`Frame` - Frame of the window. <br />
`Remove()` - Removes window. <br />
`NextMovement(Keys, Speed, DeltaTime)` - Returns CFrame. Not recommended to use.

## InputWindowData `table`
Table of settings, given to `Input Window`. <br /> <br />
`Size: "Normal"  | "Big"` - Size of the window. <br />
`Input: table` - `InputData`. <br />
`OnClicked: (Data: WindowFunctions, State: boolean)` - Called whenever button is clicked. <br />
`OnRemove: (Data: WindowFunctions)` - Called whenever window is getting removed. <br />

## InputData `table` `Dictionary`
`DefaultInput: string` - Default text, written in the textbox. <br />
`OnChange: (Data: WindowFunctions, Input: string)` - Function, that is called whenever user leaves from textbox.
<br /><br /><br /><br />
# TopBar Reference `Client`
Reference to the GAdmin's [TopBar](https://devforum.roblox.com/t/v3-topbarplus-v300-construct-intuitive-topbar-icons-customise-them-with-themes-dropdowns-captions-labels-and-much-more/1017485). <br />
![image](https://github.com/gdr1461/GAdmin/assets/114087549/057feba9-1590-4dc7-b78c-41473d5e6cb3)

See methods [here](https://1foreverhd.github.io/TopbarPlus/api/)