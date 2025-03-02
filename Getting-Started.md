# Prerequisites

* You need to install and use [XIV Launcher](https://goatcorp.github.io/) to launch the game.
* If you've ever installed GShade or ReShade they must be deleted as they interfere with this plugin and cause crashes. The dll files from GShade and ReShade must be deleted from your game folder
* XIVAlexander has also been reported to cause crashes
* The recommended runtime is [Virtual Desktop](https://www.vrdesktop.net/) for the best performance but any OpenXR runtime should work
    * See [Configuring OpenXR Runtime](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Configuring-OpenXR-Runtime) for more information



# Instructions

1. Add the plugin custom repository
    1. Open the `Dalamud settings` window by pressing `Esc` or typing `/xlsettings` into chat
    2. Go to "Experimental > Custom Plugin Repositories"
    3. Paste `https://raw.githubusercontent.com/WesleyLuk90/ffxiv-vr/refs/heads/master/PluginRepo/pluginmaster.json` into the list
    4. Click `+`
    5. Click the `Save` button
2. Install the plugin
    1. Open the `Dalamud plugins` window by pressing `Esc` or typing `/xlplugins` into the chat
    2. Click on `All Plugins` on the left
    3. Search for `FFXIV VR` and expand the plugin
    4. Click `Install`
3. For SteamVR users (Can be skipped if you don't use SteamVR)
    1. Open `Dalamud settings` from Step 1
    2. Under `General`, enable `Wait for plugins before game loads`
    3. Restart the game
4. Start VR
    1. Ensure your headset is on and connected
    2. Type `/vr start` in the chat to start VR or `/vr stop` to stop VR
    3. Options can be accessed by typing `/vr`

# Playing
* Press the Home Key (default) on your keyboard to toggle between first and third person
  * In the FFXIV settings you can enable "Character Configuration > Movement > General > Switch to 1st person view when fully zoomed in." so that you can zoom to toggle first person

## Controls
The recommended way to use this mod is with a standard controller. Switch FFXIV into controller mode in the FFIX settings under "Character Configuration". Playing using keyboard and mouse or VR controllers is possible does not work as well.

### Keyboard and Mouse
Using the mouse you can click on the UI but clicking targets does not really work. To target you need to use tab targeting and/or binding a keyboard shortcut to the controller targeting buttons.

### VR Controller
See [Controls](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Controls)