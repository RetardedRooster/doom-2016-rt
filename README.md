# DOOM RT – ray tracing for DOOM (2016), beta

> [!IMPORTANT]
> **This is AI-generated software and a beta.** The code and this documentation were written by an AI assistant (Claude
> by Anthropic), directed and tested by a human on one RTX PC (Steam version, 21:9 monitor). Expect bugs and use it at
> your own risk.

**Download:** `DoomRTSetup.exe` from the [Releases](https://github.com/RetardedRooster/doom-2016-rt/releases) page.

A Vulkan layer that adds ray traced effects to the PC version of DOOM (2016). It changes no game file and no save, only
loads into DOOM started from Steam, writes no log and sends no data.

## What it adds
- Ray traced reflections, including objects outside the screen
- Ray traced ambient occlusion
- Ray traced ambient (bounced) light
- Ray traced light shadows
- Ultrawide (21:9): HUD panels at the screen edges, and a field of view slider
- DLSS / DLAA and DLSS Ray Reconstruction (optional, see below)

## Requirements
- DOOM (2016) on Steam, running with **Vulkan** (Options > Video > Advanced > Graphics API)
- Windows 10/11 and a graphics card with Vulkan ray tracing (ray query). Only an NVIDIA RTX card has been tested.
- A recent graphics driver

## Install
1. Close the game and run `DoomRTSetup.exe` (English / Hungarian). The file is not code-signed, so Windows may warn about
   it; the SHA-256 is in the release notes.
2. Choose a folder you can write to and click **Install**. Windows asks for administrator permission once, to register the
   Vulkan layer.
3. Start DOOM from Steam, load a level and press **Home**.

The first start can take longer, because shaders are compiled again. All ray tracing effects are off the first time.
To remove the mod, click **Uninstall** in the same program.

## DLSS and Ray Reconstruction (optional, RTX cards)
The NVIDIA DLSS files are **not included**. Everything else works without them.

1. Download the newest version (310 or newer) from TechPowerUp:

   | Feature | File | Page |
   |---|---|---|
   | DLSS / DLAA | `nvngx_dlss.dll` | [NVIDIA DLSS DLL](https://www.techpowerup.com/download/nvidia-dlss-dll/) |
   | Ray Reconstruction | `nvngx_dlssd.dll` | [NVIDIA DLSS Ray Reconstruction DLL](https://www.techpowerup.com/download/nvidia-dlss-3-ray-reconstruction-dll/) |

   Frame Generation (`nvngx_dlssg.dll`) is not used.
2. In `DoomRTSetup.exe` click **Add downloaded files...** and choose both zips. Only files with a valid NVIDIA signature
   are accepted. By hand: extract the two DLLs into the `dlss` folder of the mod.
3. In the game press **Home**, turn on DLSS, then Ray Reconstruction.

## Keys
| Key | |
|---|---|
| Home | settings window (mouse, or arrow keys + Enter) |
| F9 | reflections on/off |
| F7 | ambient occlusion: off / normal / strong |
| F6 | light shadows: off / game lights / all lights |
| F5 | DLSS: off / DLAA / Quality / Balanced / Performance |
| F11 | off-screen objects: off / seen / all |

## Known limits
- Some objects can still be missing from reflections, or appear late. The shadow of something that moved while off screen
  (a lift, for example) can linger for a few seconds.
- Objects you have not looked at yet have approximate colours and lighting in reflections.
- "Off-screen objects: All" makes the game send the whole level now and then, which can cause a very short hitch. Use
  "Seen" if it bothers you.
- Turning on DLSS for the first time can freeze the picture for a few seconds.
- The first-person weapon keeps the game's own reflections and occlusion.
- The HUD move may catch elements it should not. Set "HUD to edges" to 0% if something looks out of place.
- The field of view slider, "Off-screen objects: All" and the lower DLSS modes rely on one specific version of
  `DOOMx64vk.exe`. With another version the slider does nothing, "All" behaves like "Seen", and DLSS follows the game's own
  resolution scale slider.

If something goes wrong, please open an issue with your graphics card, driver version, settings and a screenshot.

## License
The mod is free to use. `DoomRTSetup.exe` contains NVIDIA NGX code, © NVIDIA Corporation; that part may only be used under
the terms in [NVIDIA_LICENSE.txt](NVIDIA_LICENSE.txt), and may not be extracted or redistributed on its own.

Not affiliated with or endorsed by id Software, Bethesda or NVIDIA. DOOM is a trademark of its owner.
