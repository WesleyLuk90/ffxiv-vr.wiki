# Linux Setup

## Requirements

### XIVLauncher with Proton support

Install [XIVLauncher-RB](https://github.com/rankynbass/XIVLauncher.Core).

### Proton-GE

Install a separate copy of [Proton-GE](https://github.com/gloriouseggroll/proton-ge-custom). **Do not** use the Proton-GE version bundled with XIVLauncher-RB, as it is known to be incompatible. You need a standalone installation.

I recommend using [ProtonPlus](https://github.com/Daviano/protonplus) to install Proton-GE. Which version works can depend on your setup, so if one doesn't work, try another. These versions have been reported working:

- **GE-Proton10-34**
- **GE-Proton11-3** (crashes on startup for some WiVRn users)

### VR Runtime

Set up your VR runtime. Tested with:

> **Note:** I recommend avoiding Flatpak versions of Steam and WiVRn which may run into permission issues.

- [WiVRn](https://github.com/WiVRn/WiVRn)
- Steam VR

  > **Note:** If using Steam VR, make sure **Wait for plugins before game loads** is configured as described in the [Getting Started](Getting-Started) guide.

## Setup

1. Run **XIVLauncher-RB**

2. Go to **Settings > WINE**

3. Set **Wine Install** to **Custom Wine/Proton**

4. Set **Wine or Proton Binary Path** to your Proton-GE installation directory. For example:

   ```
   /home/<username>/.local/share/Steam/compatibilitytools.d/<proton-ge-version>/
   ```

5. Under the **Debug** tab, check that the following environment variable is set in the environment information:

   ```
   PRESSURE_VESSEL_IMPORT_OPENXR_1_RUNTIMES=1
   ```

   If this is missing, Proton may not be able to find your OpenXR runtime.

6. Launch FFXIV through XIVLauncher-RB to make sure it runs normally without VR.

7. Install the VR mod by following the installation instructions in the [Getting Started](Getting-Started) guide.

8. Close **FFXIV** and **XIVLauncher-RB**

9. Then launch your VR runtime and put on your headset. If using Steam VR, close Steam VR Home (it can cause the game to crash when starting VR). 

10. Check that the following symlink exists and points to the correct runtime by running:

   ```
   ls -al ~/.config/openxr/1/active_runtime.json
   ```

   The output should show a symlink pointing to your VR runtime (e.g., Steam VR or WiVRn/Monado). If the file is missing or points to the wrong runtime, your OpenXR runtime hasn't been set up properly.

11. Start **XIVLauncher-RB** and launch the game.

12. Turn on **Use alternative frame prediction** under **Advanced** in the plugin settings.

13. Start VR through the mod and it should now work. If it doesn't, see [Troubleshooting](Troubleshooting).
