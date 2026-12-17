<div align="center">

# Ark Ascended FPS Boost

**Squeeze every frame out of Unreal Engine 5 without melting your GPU.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)]()
[![Category](https://img.shields.io/badge/Type-Optimizer-green)]()
[![License](https://img.shields.io/badge/License-MIT-yellow)]()

</div>

<img src="ARK.png" width="100%" alt="Ark Ascended Performance Dashboard">

Your dinosaur freezes mid-roar while the server ticks forward. You die because your PC choked on foliage rendering, not because you played poorly. This tool strips the bloat from your launch options and forces engine configs that Epic hides in the default menu. You get stable frametimes and faster load-ins.

## 🚀 Quick start

1. Grab the archive from the **Download** section below.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Close Ark Survival Ascended completely (check Task Manager).
4. Right-click `Install.exe` and select **Run as administrator**.
5. Press the hotkey to apply the profile, then launch the game.

No compiler needed. No source code to build. Just the executable.

## 🛡️ Before the first launch

*   **SmartScreen/Defender**: Windows flags unsigned executables. Click "More info" → "Run anyway" or add the folder to your antivirus exclusions.
*   **VC++ Redistributable**: If the app refuses to start, install the latest Microsoft Visual C++ Redistributable x64 package.
*   **Close Overlays**: Disable Discord Overlay, MSI Afterburner, and RivaTuner Statistics Server. They hook into the DX12 pipeline and cause conflicts with config injectors.
*   **Display Mode**: Use Borderless Windowed mode if the in-game overlay fails to appear. Fullscreen Exclusive sometimes locks the resolution handler.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🎮 **Launch Option Injector** | Forces `-USEALLAVAILABLECORES` and `-HighPriority` at startup. |
| 📉 **Foliage Density Cap** | Limits grass and bush draw distance to 50% of default. |
| 💾 **Config Cleaner** | Strips broken cache entries from `GameUserSettings.ini`. |
| 🧹 **Background Killer** | Terminates 12+ common telemetry processes before launch. |
| ⚡ **Shader Pre-cache** | Prioritizes shader compilation threads for CPU-bound systems. |
| 🖥️ **Resolution Lock** | Prevents accidental upscaling beyond native monitor refresh. |
| 🔄 **One-Click Revert** | Restores original `.ini` backups if frames drop unexpectedly. |

## ⚙️ Settings that matter

*   **Foliage Reduction**: Set to **Medium** for PvP visibility, **Low** for pure FPS. High foliage kills performance in the Redwood biomes.
*   **Thread Priority**: Keep at **High**. Do not use "Realtime" — it starves the audio driver and causes stuttering.
*   **Background Cleanup**: Enable this only if you have <16GB RAM. It closes browsers and launchers aggressively.
*   **Shadow Quality**: The tool forces shadows to **Epic** or **Medium** depending on your GPU VRAM detection. Override manually if you have an RTX 4090.

## 🙋 Who it's for

*   **The Mid-Range Gamer**: You have an RTX 3060 or RX 6600 and struggle to hold 60 FPS in bases.
*   **The Competitive Raider**: You need consistent frametimes during turret fights where every millisecond counts.
*   **The Laptop User**: You need to throttle background noise to prevent thermal throttling during long sessions.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 |
| **Runtime** | Microsoft Visual C++ Redistributable 2015-2022 |
| **Rights** | Administrator privileges required for process termination |
| **Anti-Cheat** | Works alongside BattlEye; user-space only, no memory injection |
| **Disk** | 50 MB free space for backups and logs |

## 💡 Tips

*   **Verify Files First**: Run a Steam/Epic file verification before applying boosts. Corrupted shaders cause crashes regardless of optimization.
*   **Update Drivers**: Nvidia and AMD release game-ready drivers for Ark frequently. Old drivers ignore new engine calls.
*   **Monitor Temps**: This tool pushes your hardware harder. If your GPU hits 85°C+, lower the in-game resolution scale instead of relying solely on software tweaks.

> Anti-cheat systems evolve. This tool modifies local config files and launch arguments only. It does not inject code into the game process. Always test new settings on a character you can afford to lose.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool operates entirely in user-space. It edits `.ini` files and sets launch parameters, which are standard Windows operations. It does not read or write game memory. However, always exercise caution with third-party tools.
</details>

<details>
<summary>Why does Defender flag it as a virus?</summary>
Because it terminates other processes and modifies system-level launch arguments. This is typical behavior for optimizers but triggers heuristic scans. Add an exclusion for the folder.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. To kill background telemetry processes and set high-priority threads, the OS requires elevated privileges. Without admin rights, the background cleaner will fail silently.
</details>

<details>
<summary>Does it survive a game update?</summary>
Mostly. Game updates often overwrite `GameUserSettings.ini`. The tool detects this and prompts you to re-apply the boost after every major patch.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Not in the current build. The profiles are pre-tuned for common hardware tiers (Low, Mid, High). Custom config editing is risky and may break the revert function.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are stored in the `backups` subfolder within the tool directory. Original game configs remain in `%LOCALAPPDATA%\ArkAscended\Saved\Config\WindowsNoEditor`.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on hotkey** | Run as Admin. Check if Ark is already running in Task Manager. |
| **Game crashes on launch** | Revert changes using the "Restore Backup" button. Verify game files on Steam/Epic. |
| **FPS drops after 1 hour** | Disable the "Shader Pre-cache" feature. It may cause memory leaks on systems with <16GB RAM. |

## 📥 Download

1. Download the zip archive from the link below.
2. Extract all files to a new folder.
3. Run `ASA_Booster.exe` as administrator.

👉 **[Get the latest build](https://ark-asa-boost.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial community project. Not affiliated with, endorsed by, or connected to Studio Wildcard or Epic Games.
