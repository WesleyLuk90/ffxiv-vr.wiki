# VR Settings

Access the plugin settings by typing `/vr` into the chat

## General

* Start VR / Stop VR
    * Start or stop VR session from the settings
* Start VR at game launch if headset is available
    * Launches VR when the game is started
* Keep game window always on top
    * Keeps the game window on top while VR is active, prevents other windows from blocking mouse clicks in the game

## View

* Recenter Camera on View Change
    * Recenters the camera when switching between first and third person
* Disable cutscene black bars
    * Disables the black bars during cutscenes so you can look around
* Switch View Mode when Entering Combat
    * Automatically switches between first person and third person when entering combat
* World Scale
    * Makes the world bigger and smaller
* Gamma
    * Adjust the gamma

## UI

* UI Distance
    * Adjust how far away the floating game UI is
* UI Size
    * Adjust the size of the floating game UI
* UI Curvature
    * Adjust the curvature of the floating game UI screen
* Keep UI In Front
    * Keeps the UI in front of everything in the game world
* Scale the game window to fit on screen
    * Scales the game window to fit on screen
    * Allows your mouse to access the entire game window
    * Allows streaming the game window
* Switch HUD layout when starting VR / Switch HUD layout when stopping VR
    * Configure a different hud layout when starting and stopping VR
* UI Snap Angle
    * Moves the UI in front of you when you turn your head far enough. Set to 180 to disable.

## Controls

See [Controls](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Controls) for more information

## First Person

* Disable Auto Face Target
    * Disable the auto face target game setting while in first person
* Use Standard Movement
    * Switches to Standard Movement in first person
* Height offset
    * Adjust the first person camera height offset
* Head Relative Movement
    * Movement is relative to your head facing direction
* Camera follows Head
    * Moves the camera to follow the movement of your characters head
* Camera is locked to Head
    * Locks the camera to stay in your characters head and ignores movement from moving around
* Hide Body
    * Hides your body while in first person
* Prevent camera from changing flying height
    * Disables camera tilt while flying, the flying keys can still be used to fly up and down (Space, Ctrl+Space, B and Y buttons)
* Disable motion tracking in combat
    * Disables motion tracking while in combat
* Enable hand tracking
    * Use hand tracking to move your characters hands and fingers (Only some headsets supported)
* Enable controller tracking
    * Use your VR controllers to move your characters hands
* Enable body tracking
    * Use body tracking to move your characters hands, fingers and upper body (Only some headsets supported)

## Third Person

* Fixed camera height
    * Keeps the camera a fixed height relative to your character, by default this keeps the game floor matched to your actual floor
* Height offset
    * Adjust the fixed camera height (range -3 to 3)
* Side offset
    * Adjust the camera side offset (range -3 to 3)
* Forward offset
    * Adjust the camera forward offset (range -3 to 3)
* Keep the camera level
    * Keeps the camera level with the real horizon
* Keep the cutscene camera level
    * Keeps the cutscene camera level with the real horizon, disable to ensure camera looks at the original cutscene direction. Enabling this can cause clipping during cutscenes.
* Prevent camera from changing flying height
    * Disables camera tilt while flying, the flying keys can still be used to fly up and down (Space, Ctrl+Space, B and Y buttons)

## Game Config

Can be used to change game configuration options so that they only apply when VR is active.

## Advanced

* Disable shader mod check
    * Disable the check for ReShade/GShade dlls (Requires Game Restart)
* Disable VR controllers
    * Completely disables VR controller input. Enable this option if the motion controls trigger random buttons.
* Use alternative frame prediction
    * Turn this on if you use Linux. It fixes the `ConvertTimeToWin32PerformanceCounter` error when starting VR.
