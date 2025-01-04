# Performance
- For performance, decreases the display limits in FFXIV
  - `System Configuration > ... > Display Limits > Character and Object Quantity > Minimum`
- To remove the ghost outline around characters
  - `System Configuration > Graphics Settings -> Edge Smoothing (Anti-aliasing) > Off (or FXAA)`

# VR Settings

Access the plugin settings by typing `/vr` into the chat

## General

* Start VR at game launch if headset is available
    * Launches VR when the game is started
* Keep game window always on top
    * Keeps the game window on top while VR is active, prevents other windows from blocking mouse clicks in the game

## View
* Recenter Camera on View Change
    * Recenters the camera when switching between first and third person
* Disable cutscene black bars
    * Disables the black bars during cutscenes so you can look around
* World Scale
    * Makes the world bigger and smaller
* Gamma
    * Adjust the gamma
## UI

* UI Distance
    * Adjust how far away the floating game UI is
* UI Size
    * Adjust the size of the floating game UI
* Keep UI In Front
    * Keeps the UI in front of everything in the game world
* Scale the game window to fit on screen
    * Scales the game window to fit on screen
    * Allows your mouse to access the entire game window
    * Allows streaming the game window
* Switch HUD layout when starting VR/Switch HUD layout when stopping VR
    * Configure a different hud layout when starting and stopping VR
* UI Snap Angle
    * Moves the UI in front of you when you turn your head far enough
## Controls
Allows you to configure your VR controller bindings.

### Layers (which work similar to keyboard layers) can be configured to allow button combinations.

If a button is configured with a layer then holding that button down will activate that layer's key bindings. For example
```
Layer 1: Left Grip is bound to Layer2
Layer 2: X Button is bound to Select
```
Holding `Left Grip` activates Layer 2, then pressing the `X button` presses `Select`

*

### Other
* Left Stick Deadzone/Right Stick Deadzone
    * The left and right stick deadzones if your controllers have drift issues


# Commands

- Configuration can be changed using commands using `/vr config <name> <value>`, e.g. `/vr config UISize 1.5`
  - For a list of available configuration see the options in the [code](https://github.com/WesleyLuk90/ffxiv-vr/blob/master/FfxivVr/config/ConfigWindow.cs#L86)

- The view can be recentered with `/vr recenter`
