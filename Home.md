gm_console wiki
=====
Welcome to the gm_console wiki. Here you will find documentation for this module. For installation instructions and the like, see README.md in the repository.

## console library
<a name="console.Initialize" href="#console.Initialize">`console.Initialize()`</a>

Initializes a new console instance. Please note that the CONSOLE:* functions can only interact with the original console instance, and you probably shouldn't create more instances anyway. To show this new instance, use console.Activate() after creating it.

<a name="console.Activate" href="#console.Activate">`console.Activate()`</a>

Activates and makes the console visible.

<a name="console.Hide" href="#console.Hide">`console.Hide()`</a>

Hides the console.

<a name="console.Clear" href="#console.Clear">`console.Clear()`</a>

Clears the console.

<a name="console.IsConsoleVisible" href="#console.IsVisible">`console.IsVisible()`</a>

Returns true if the console is visible.

<a name="console.Get" href="#console.Get">`console.Get()`</a>

Returns the Console class instance.

## Console class
<a name="CONSOLE_GetName" href="#CONSOLE_GetName">`CONSOLE:GetName()`</a>

Returns the name of the console panel (`"GameConsole"`).

<a name="CONSOLE_GetClassName" href="#CONSOLE_GetClassName">`CONSOLE:GetClassName()`</a>

Returns the class name of the console panel (`"CGameConsoleDialog"`).

<a name="CONSOLE_GetDescription" href="#CONSOLE_GetDescription">`CONSOLE:GetDescription()`</a>

Returns a list of properties of the console panel. Not very useful.

<a name="CONSOLE_GetParent" href="#CONSOLE_GetParent">`CONSOLE:GetParent()`</a>

Returns the parent panel of the console panel. Usually `[NULL Panel]`.

<a name="CONSOLE_SetVisible" href="#CONSOLE_SetVisible">`CONSOLE:SetVisible(bool visible)`</a>

Sets the visibility of the console panel. True for visible, false for invisible.

<a name="CONSOLE_IsVisible" href="#CONSOLE_IsVisible">`CONSOLE:IsVisible()`</a>

Returns true if the console panel is visible.

<a name="CONSOLE_IsOpaque" href="#CONSOLE_IsOpaque">`CONSOLE:IsOpaque()`</a>

Returns true if the console panel is opaque. It isn't.

<a name="CONSOLE_SetTitle" href="#CONSOLE_SetTitle">`CONSOLE:SetTitle(string title)`</a>

Sets the title of the console panel shown on its title bar.

<a name="CONSOLE_SetTitleBarVisible" href="#CONSOLE_SetTitleBarVisible">`CONSOLE:SetTitleBarVisible(bool visible)`</a>

Sets the visibility of the console panel title bar. True for visible, false for invisible.