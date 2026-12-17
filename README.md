<div align="center">

# Tarkov FPS Optimizer

**Stabilize framerates, reduce stutters and clear memory bloat before every raid.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://github.com) [![Category](https://img.shields.io/badge/Type-Optimizer-green)](https://github.com) [![License](https://img.shields.io/badge/License-MIT-yellow)](https://github.com)

</div>

<img src="FPSTarkov.png" width="100%" alt="Tarkov FPS Optimizer Interface">

You load into Lighthouse and the frame time spikes to 40ms just as you peek a corner. That stutter costs you the gunfight. This tool forces Windows to prioritize Tarkov, clears standby memory and applies proven launch arguments so your GPU stays fed.

## 🚀 Quick start

1. Download the archive from the section at the bottom of this page.
2. Extract the folder to your desktop or a dedicated tools directory.
3. Right-click `Install.exe` and select **Run as administrator**.
4. Click "Optimize" before launching the game client.

No compiler. No driver. Just a clean executable that tweaks OS-level settings.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" > "Run anyway" or add the folder to your antivirus exclusions.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64).
*   **Close Overlays:** Discord, MSI Afterburner and RivaTuner statistics often conflict with injection-free overlays. Disable them for best results.
*   **Display Mode:** Use Borderless Windowed mode if you experience input lag after optimization.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🧹 **RAM Cleaner** | Flushes standby list to free up to 2GB of usable memory for textures. |
| ⚡ **Process Priority** | Sets Tarkov to "High" priority and disables power-saving throttling on CPU cores. |
| 🎮 **Launch Flags** | Applies `-malloc` and `-useAllAvailableCores` arguments automatically via shortcut patching. |
| 📉 **Background Kill** | Suspends non-essential services like Cortana, Search Indexer and Telemetry during raids. |
| 🖥️ **GPU Tuning** | Forces maximum performance mode in NVIDIA/AMD control panel profiles for `escapefromtarkov.exe`. |
| 📊 **Session Stats** | Displays pre-and post-optimize FPS estimates based on hardware sensors. |

## ⚙️ Settings that matter

*   **Aggressive Clean:** Default is OFF. Enable only if you have 16GB RAM or less. It clears cache more frequently but may cause minor texture pop-in.
*   **CPU Affinity:** Leave on "Auto" unless you know your specific core layout. Manual masking often reduces performance on Ryzen CPUs.
*   **Power Plan:** The tool switches Windows to "Ultimate Performance". Ensure your PSU can handle sustained load.

## 🙋 Who it's for

*   **The 16GB User:** You hit memory ceilings on big maps like Streets of Tarkov. This clears the junk so the game breathes.
*   **The Stutter Hater:** Your FPS is fine, but micro-freezes ruin aim. This stabilizes frame times by killing background interrupts.
*   **The Old Hardware Owner:** You need every drop of CPU cycle. This strips Windows down to the bare metal for gaming.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10/11 (64-bit) |
| **Runtime** | .NET 6.0 Desktop Runtime |
| **Rights** | Administrator (required for process priority and service suspension) |
| **Anti-Cheat** | Works alongside BattleEye. User-space only. No memory injection. |
| **Disk** | < 50MB |

## 💡 Tips

*   **Run Before Every Raid:** Memory leaks accumulate. A fresh optimize ensures clean RAM for each match.
*   **Don't Alt-Tab:** Minimizing Tarkov often resets priority levels. Keep the game focused.
*   **Check Temps:** Higher FPS means higher GPU load. Monitor thermals to avoid thermal throttling.

> **Note:** Anti-cheat systems update frequently. This tool operates externally and does not touch game memory, but always use conservative settings. Test on an account you can afford to lose.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool does not inject code, read memory or modify game files. It only changes Windows settings and launch arguments. However, any third-party software carries a non-zero risk. Use at your own discretion.
</details>

<details>
<summary>Why does Defender flag it?</summary>
It modifies system processes and registry keys for performance. This behavior looks like malware to heuristic scanners. Add an exclusion for the folder.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. Changing process priority and suspending system services requires elevated privileges.
</details>

<details>
<summary>Does it survive a game update?</summary>
Yes. It targets the executable name and Windows OS, not specific game version offsets.
</details>

<details>
<summary>Can I make my own profiles?</summary>
The current build uses a standardized "Tarkov" profile tuned for stability. Custom profiles are not yet supported.
</details>

<details>
<summary>Where are configs stored?</summary>
Settings are saved in `%appdata%/TarkovBoost/config.json`. You can edit this file manually if needed.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as Administrator. Check if .NET 6.0 is installed. |
| **Game crashes on launch** | Revert launch flags in the tool. Disable "Aggressive Clean". |
| **FPS drops after optimize** | Your background apps were helping. Disable "Background Kill". |

## 📥 Download

1.  Scroll to the link below.
2.  Click to download the latest compiled build.
3.  Extract and run.

👉 **[Get the latest build](https://tarkov.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Battlestate Games.
