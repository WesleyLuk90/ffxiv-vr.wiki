# Improving FPS

- Make sure the game's frame rate limiter isn't capping VR, the game renders one frame per eye so a 60 fps cap can limit VR to around 30 fps
  - `System Configuration > Display Settings > Frame Rate > None`
- In general, lower the game's graphics settings, VR renders the game twice per frame so settings that run well on a monitor may be too heavy in VR
- Decrease the display limits
  - `System Configuration > ... > Display Limits > Character and Object Quantity > Minimum`
- Areas with lots of other players like major cities cause the most lag

# Tips

- To remove the ghost outline around characters
  - `System Configuration > Graphics Settings -> Edge Smoothing (Anti-aliasing) > Off (or FXAA)`
  - Disable DLSS/FSR upscaling
    - `System Configuration > Graphics Settings -> Graphics Upscaling > AMD FSR`
    - `System Configuration > Graphics Settings -> 3D Resolution Scaling > 100`
    - `System Configuration > Graphics Settings -> Enable dynamic resolution > Off`
- To move at full speed in first person, disable "Use Standard Movement" and optionally disable "Disable Auto Face Target"

# Commands

- Configuration can be changed using commands using `/vr config <name> <value>`, e.g. `/vr config UISize 1.5`
  - For a list of available configuration see the options in the [code](https://github.com/WesleyLuk90/ffxiv-vr/blob/master/FfxivVr/config/ConfigWindow.cs#L86)

- The view can be recentered with `/vr recenter`
