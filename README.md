# DOOM RT – ray tracing for DOOM (2016)

> [!IMPORTANT]
> **This is AI-generated software.** The code and this documentation were written by an AI assistant (Claude
> by Anthropic), directed and tested by a human on one RTX PC (Steam version, 21:9 monitor). Expect bugs and use it at
> your own risk.

**Download:** `DoomRTSetup.exe` from the [Releases](https://github.com/RetardedRooster/doom-2016-rt/releases) page.

A Vulkan layer that adds ray traced effects to the PC version of DOOM (2016). It changes no game file and no save, only
loads into DOOM started from Steam, writes no log and sends no data. It also keeps [backup copies of your saves](#save-backups).

## What it adds
- Ray traced reflections, including objects outside the screen, also on glass (windows, panes, display covers)
- Ray traced ambient occlusion
- Ray traced ambient (bounced) light
- Ray traced light shadows
- Effect lights: fires, torches, explosions, sparks, screens and glowing strips light their surroundings and cast shadows
- Smoother baked shadows (no more blocky edges), stronger surface detail and finer textures when upscaling
- Ultrawide (21:9): HUD panels at the screen edges, and a field of view slider
- AMD FSR 3.1 upscaling (included)
- DLSS / DLAA, DLSS Ray Reconstruction and DLSS Frame Generation (optional, see below)
- An in-game settings window (**Home**), shown as a handheld terminal, with a short description for every option
- Automatic backup copies of your saves

## Requirements
- DOOM (2016) on Steam, running with **Vulkan** (Options > Video > Advanced > Graphics API)
- Windows 10/11 and a graphics card with Vulkan ray tracing (ray query). Only one NVIDIA RTX card has
  been tested; AMD and Intel cards are untested.
- A recent graphics driver

## Install
1. Close the game and run `DoomRTSetup.exe` (English / Hungarian). The file is not code-signed, so Windows may warn about
   it; the SHA-256 is in the release notes.
2. Choose a folder you can write to and click **Install**. Windows asks for administrator permission once, to register the
   Vulkan layer.
3. Start DOOM from Steam, load a level and press **Home**.

The first start can take longer, because shaders are compiled again.
To remove the mod, click **Uninstall** in the same program.

## Default settings
Ray tracing turns on by itself when a level loads, with fairly heavy settings: reflections, strong ambient occlusion and
light, shadows for all lights, effect lights, multi-bounce light and upscaling on **Quality**. If it runs too slowly, press
Home and lower "Upscaling" first, then "Light shadows", "Light bounces" and "Distance". **All off** gives you the original picture.

| Your card | Upscaler |
|---|---|
| NVIDIA, with the DLSS file added | DLSS |
| NVIDIA without it, AMD and others | FSR 3.1 |

You can switch with "Upscaler" in the window. If you had an older version, your `doomrt.ini` settings are kept; use the
**Defaults** button to get the current ones.

## DLSS files (optional, RTX cards)
The NVIDIA DLSS files are **not included**. Everything else works without them.

1. Download the newest version (310 or newer) from TechPowerUp:

   | Feature | File | Page |
   |---|---|---|
   | DLSS / DLAA | `nvngx_dlss.dll` | [NVIDIA DLSS DLL](https://www.techpowerup.com/download/nvidia-dlss-dll/) |
   | Ray Reconstruction | `nvngx_dlssd.dll` | [NVIDIA DLSS Ray Reconstruction DLL](https://www.techpowerup.com/download/nvidia-dlss-3-ray-reconstruction-dll/) |
   | Frame Generation (RTX 40 or newer) | `nvngx_dlssg.dll` | [NVIDIA DLSS Frame Generation DLL](https://www.techpowerup.com/download/nvidia-dlss-3-frame-generation-dll/) |
2. In `DoomRTSetup.exe` click **Add files...** and choose the zips. Only files with a valid NVIDIA signature are accepted.
   By hand: extract the DLLs into the `dlss` folder of the mod.
3. Restart the game. DLSS and frame generation (2x) are then used by default. Ray Reconstruction is off by default; it needs
   DLSS and does not work together with FSR. Frame generation also needs "Hardware-accelerated GPU scheduling" in Windows.

## Keys
| Key | |
|---|---|
| Home | settings window (mouse, or arrow keys + Enter) |
| F9 | reflections on/off |
| F7 | ambient occlusion: off / normal / strong |
| F6 | light shadows: off / game lights / all lights |
| F5 | upscaling: off / DLAA / Quality / Balanced / Performance |
| F11 | off-screen objects: off / seen / all |
| End | noclip: fly through walls on/off (also in the window) |

## Save backups
When the game starts, and every 5 minutes while it runs, the mod copies your saves to `Documents\DoomRT Save Backups` if they
changed. The saves themselves are only read. The last 40 copies are kept, and damaged (zeroed) saves are not copied. To restore
one, close the game and copy its files back to `Saved Games\id Software\DOOM\base\savegame.user`.

## More options
These are in `doomrt.ini` next to the mod, under `[doomrt]`, and are read when the game starts. Add the line if it is missing.

| Setting | Default | |
|---|---|---|
| `screen_light` | 200 | light of screens and glowing strips, in percent |
| `normal_strength` | 135 | strength of surface bumps; 100 = original, up to 199 |
| `texture_detail` | 75 | texture detail when upscaling, 30-100; lower = finer |
| `smooth_lightmap` | 1 | smoother baked shadows; 0 = original |
| `save_backup` | 1 | save backups; 0 = off |

## Known limits
- The brightness of effect lights is an estimate, so some may look too strong or too weak. Adjust "Spark light", "Effect light"
  and "Darkness" in the window, or set "Effect lights" to Previous for a brighter look closer to the original. Effect lights
  need "Ambient light" or "Light shadows" to be on.
- Some objects can still be missing from reflections, or appear late. The shadow of something that moved while off screen
  (a lift, for example) can linger for a few seconds.
- Objects you have not looked at yet have approximate colours and lighting in reflections.
- "Off-screen objects: All" makes the game send the whole level now and then, which can cause a very short hitch. Use
  "Seen" if it bothers you.
- Noclip: leaving the level or skipping a trigger can break a mission, so switch it off before a checkpoint. It works in
  single player only.
- Turning on DLSS for the first time can freeze the picture for a few seconds.
- Frame generation adds some input delay. Turn it off in the window if you notice it.
- While the settings window is open, your hands and weapon are hidden, and the terminal is held by your character's own
  hands (read from the running game; no game files are included or saved). Before a level has loaded you see plain gloves
  instead. Set "Animation" to Off in the window to turn off the animation and this.
- The first-person weapon keeps the game's own reflections and occlusion.
- The HUD move may catch elements it should not. Set "HUD to edges" to 0% if something looks out of place.
- The field of view slider, "Off-screen objects: All" and the lower upscaling modes rely on one specific version of
  `DOOMx64vk.exe`. With another version the slider does nothing, "All" behaves like "Seen", and upscaling follows the game's own
  resolution scale slider.

If something goes wrong, please open an issue with your graphics card, driver version, settings and a screenshot.

## License
The mod is free to use. `DoomRTSetup.exe` contains NVIDIA NGX code, © NVIDIA Corporation; that part may only be used under
the terms in [NVIDIA_LICENSE.txt](NVIDIA_LICENSE.txt), and may not be extracted or redistributed on its own.
It also contains the AMD FSR 3.1 library, © Advanced Micro Devices, Inc., see [AMD_LICENSE.txt](AMD_LICENSE.txt).

Not affiliated with or endorsed by id Software, Bethesda, NVIDIA or AMD. DOOM is a trademark of its owner.
