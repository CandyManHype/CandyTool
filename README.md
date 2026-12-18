# CandyTool

**English** · [Deutsch](README.de.md)   |   Windows x64   |   By CandyManHype

## When the FPS counter looks fine but the game still stutters

CandyTool puts frame times, temperatures, clock speeds and power draw over your game. Compare two runs of the same scene, then save the settings that suit that game. The overlay, fan controls and GPU tools work together, and you decide which ones to use.

**[Download CandyTool for Windows](https://github.com/CandyManHype/CandyTool/releases/latest/download/CandyTool-Setup.exe)**  ·  [Latest release](https://github.com/CandyManHype/CandyTool/releases/latest)  ·  **[Give feedback](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTool%5D%20)**

![The Tiles overlay on dark, bright and colourful backgrounds with sample CPU, GPU and FPS readings](docs/overlay.png)

*Screenshots show example configurations. For the current version, see [Releases](https://github.com/CandyManHype/CandyTool/releases/latest).*

*The same overlay on three backgrounds. All readings here are simulated.*

## Make sense of a frame drop

1. In **Sensors**, start with FPS, 1% lows, frame time, GPU load and CPU temperature. Frame time tells you how long each frame took. The 1% low helps reveal dips that an average can hide.
2. Choose a compact layout in **Design**. Adjust the font, colours, opacity, width and screen position. Save your own variation or switch between tiles, glass panels, a telemetry strip and other designs.
3. Pick a repeatable scene. Use the benchmark hotkey to record one run, change one setting and repeat. Compare runs grouped by settings, then open a session report to inspect the FPS history and temperature peaks.

## Set up each game once

| Feature | What you can do |
| --- | --- |
| Game profiles | Link games to sensor sets, overlay designs and fan profiles. Switch automatically when a configured game starts. |
| FPS limiter | Set a global cap or a limit for one game. Toggle it by hotkey and manage supported RTSS or NVIDIA options. |
| DLSS, FSR and XeSS | See which versions your games use. Back up, replace or restore compatible upscaler files and manage supported NVIDIA driver overrides. Check the game’s rules before changing files, especially in multiplayer. |
| Frame generation | Compare displayed and native frame rates where the data is available. An ≈ marks estimated readings. |
| Session reports | Review the last session and compare benchmark runs for a game. Results depend on the scene, hardware and settings. |

## Keep noise and lighting under control

**Fans and pumps.** Use the setup assistant to identify supported outputs, pair speed sensors and create temperature curves. Try a quiet desktop profile and a separate gaming profile. Enable control for each output you want CandyTool to manage.

![Fan profiles and individual controls for simulated fans and a pump in the German interface](docs/luefter.png)

**GPU tuning.** On compatible hardware, adjust power limits, clock offsets and voltage/frequency curves, or explore automatic tuning. Check stability after changes. You can use the overlay with tuning disabled.

**RGB and diagnostics.** Synchronize compatible lighting or tie colours to a temperature. The system check helps identify missing permissions, sensor drivers and unavailable data sources. Some readings and controls need administrator rights, a compatible driver or separate software such as RTSS.

## What stays active?

Use **Overlay on/off** in the tray or assign a shortcut in Settings. Hiding the overlay stops drawing it. Sensors, hotkeys and enabled fan or lighting controls can continue. If you have enabled GPU tuning at sign-in, its separate task can also run. CandyHub can stay closed.

## Installation and licensing

Run **CandyTool-Setup.exe** and open CandyTool from the Windows Start menu. You can install CandyTool on its own or through [CandyHub](https://github.com/CandyManHype/CandyHub). English is the default. You can switch to German in **Settings**.

- **Individual key** – Activate it in the app it belongs to. Existing individual keys still work.
- **CandyHub key** – Open **Manage licence** in CandyHub, enter your `CSU-` key and choose **Activate offline**. Restart any open apps. One key covers all three apps on this PC under the same Windows account.
- **Need a key?** Use the request option in the app’s activation window. Share your PC ID privately. Downloading the installer again on the same PC does not require another key.

Choose **Check for updates** below the logo to check GitHub. The app verifies the signature on the release information and checks the downloaded file against its checksum.

## What would you change?

**[Give feedback](https://github.com/CandyManHype/CandyHub/issues/new?title=%5BCandyTool%5D%20)** · [Browse existing reports](https://github.com/CandyManHype/CandyHub/issues)

Which game, GPU and overlay layout were you using? Tell us when the issue appeared and whether hiding the overlay changed it. Please include the app version.

**Give feedback** at the bottom left opens a draft on GitHub. Opening the draft sends its text to GitHub and may save it in browser history. Review it before posting with your GitHub account. Issues are public, reviewed with AI assistance and answered in the same thread. Leave out keys, PC IDs, personal details, private logs and security vulnerabilities.

---

[CandyHub](https://github.com/CandyManHype/CandyHub)  ·  [CandyTweak](https://github.com/CandyManHype/CandyTweaks)  ·  [CandyRacing](https://github.com/CandyManHype/CandyRacing)
