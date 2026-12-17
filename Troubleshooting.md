## General tips
* If the plugin is not working, try disabling all other plugins in Dalamud
* Try a different runtime, see [Configuring OpenXR Runtime](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Configuring-OpenXR-Runtime) for more information

## Quest Link or Air Link
Restart Quest Link/Air Link and the Occulus VR Runtime Service

## The game crashes
Make sure GShade and Reshade are completely deleted from your game folder

## Steam VR is stuck `Waiting for game`
Make sure you've enabled `Wait for plugins before game loads` from the [Instructions](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Getting-Started)

## Linux: DirectX error when the game starts
If the game only crashes while your headset is connected, try a different Proton-GE version from the list in [Linux Setup](https://github.com/WesleyLuk90/ffxiv-vr/wiki/Linux-Setup). The Wine log may mention `VK_KHR_external_memory_fd`.

## Linux: `Failed to ConvertTimeToWin32PerformanceCounter`
Update the plugin, turn on `Use alternative frame prediction` in the plugin settings, then start VR again. This setting doesn't work in versions 0.0.78 to 0.0.85.

## There is a big black box blocking your view
~~One of your other plugins is likely incompatible with this one, try disabling all your other plugins~~

This should no longer be an issue.

Reported Incompatible Plugins

- Splatoon
- vnavmesh
- Browsingway