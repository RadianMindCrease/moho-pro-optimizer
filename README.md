<div align="center">

# Moho Pro Optimizer

**Stop waiting for renders. Start animating.** ⚡

[![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge)](https://github.com)
[![Category](https://img.shields.io/badge/Category-Optimizer-green?style=for-the-badge)](https://github.com)
[![License](https://img.shields.io/badge/License-MIT-orange?style=for-the-badge)](https://github.com)
[![Version](https://img.shields.io/badge/Version-1.0-stable?style=for-the-badge)](https://github.com)

</div>

<img src="MOHOPRO.png" width="100%" alt="Moho Pro Interface Optimization Dashboard">

You know the feeling. You tweak a bone rig, hit play, and the timeline stutters. The preview lags behind your cursor. You spend more time waiting for the viewport to catch up than actually creating keyframes. **Moho Pro Optimizer** fixes this bottleneck. It strips away the background overhead, clears the bloated cache files that slow down disk I/O, and applies proven rendering tweaks to keep your viewport snappy even with complex rigs.

## 🙋 Who it's for

🎨 **Riggers dealing with heavy hierarchies.** If your character has 50+ bones and nested meshes, this keeps the preview fluid.
⏳ **Animators on tight deadlines.** Stop losing hours to slow render times and export crashes.
💻 **Users with mid-range hardware.** Squeeze every drop of performance out of your CPU and GPU without buying new gear.
🧹 **Studio managers.** Keep shared workstations clean and fast for the whole team.

## 💭 Why this exists

Moho Pro is powerful, but its default settings prioritize quality over speed in ways that often hurt real-time performance. The software accumulates gigabytes of temporary cache data that it rarely cleans up properly. We built this tool because we were tired of manually digging through AppData folders and guessing which render settings would actually help. This is the automation we wished we had.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🧹 **Auto-Cache Purge** | Deletes stale temporary files that clog your drive and slow down project loading. |
| ⚡ **Render Thread Priority** | Forces Moho to use high-priority CPU threads for faster viewport playback. |
| 🖼️ **Viewport Quality Toggle** | Instantly switches between "Draft" and "Final" render modes with one hotkey. |
| 💾 **Memory Leak Fix** | Clears unused assets from RAM after every export, preventing crashes during long sessions. |
| 🎞️ **Preview Buffer Boost** | Allocates more RAM to the timeline preview, reducing stutter on complex frames. |
| 🔄 **Auto-Safe Save** | Creates lightweight backup snapshots before heavy renders, so you never lose work. |

## ⚙️ How it works

1. **Launch the Optimizer.** Run the tool as administrator once to allow system-level tweaks.
2. **Detect Installation.** It automatically finds your Moho Pro install path and current version.
3. **Apply Profile.** Choose "Lightweight" for speed or "Balanced" for quality. Click "Optimize".
4. **Restart Moho.** The changes take effect immediately upon restarting the animation software.
5. **Animate.** Enjoy a smoother timeline and faster exports.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit) |
| **Software** | Moho Pro 12 or newer |
| **Permissions** | Admin rights required for registry and process priority changes |
| **Hardware** | Any CPU with 2+ cores; SSD recommended for cache operations |

## 💡 Tips & tricks

*   **Start with "Balanced".** Don't jump to max performance immediately. Test the "Balanced" profile first to ensure visual fidelity remains acceptable for your style.
*   **Clear Cache Weekly.** Even with auto-cleaning, if you work on massive projects, run the manual "Deep Clean" button once a week.
*   **Use Draft Mode for Blocking.** When you are just setting key poses, toggle the "Draft Viewport" mode. It disables anti-aliasing and shadows, giving you a massive FPS boost.
*   **Close Background Apps.** The optimizer frees up resources, but Chrome tabs still eat RAM. Close them for best results.

> **Note:** Always save your work before applying new optimization profiles. While these settings are tested extensively, every rig and computer configuration is unique.

## ❓ FAQ

<details>
<summary>Will this affect the quality of my final render?</summary>
No. The optimizations primarily target viewport playback and temporary file management. The final export uses Moho's native engine, just with cleaner memory allocation.
</details>

<details>
<summary>Does it work with Moho Debut?</summary>
It is designed specifically for Moho Pro due to its deeper rendering pipeline. Some features may work on Debut, but full support is not guaranteed.
</details>

<details>
<summary>Can I revert the changes?</summary>
Yes. The tool creates a backup of your original config files. Click "Restore Defaults" in the app to go back to stock settings.
</details>

<details>
<summary>Does it reduce export times?</summary>
Indirectly, yes. By freeing up RAM and CPU priority, the export process faces less contention from other system processes, often resulting in faster completion.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Viewport still laggy** | Ensure you are using an SSD for your cache folder. HDDs are too slow for real-time rigging. |
| **Colors look washed out** | You might be stuck in "Draft" mode. Toggle the viewport quality hotkey or restart Moho. |
| **Tool won't launch** | Right-click and select "Run as Administrator". It needs permission to adjust process priorities. |
| **Crashes on export** | Revert to "Default" settings. Your specific rig might rely on a default behavior we optimized away. |

## 📥 Download

1. Download the latest release package.
2. Extract the contents to a folder of your choice.
3. Run `install.exe` and follow the on-screen prompts.

👉 **[Get the latest build](https://mohopro.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Lost Marble or the Moho Pro development team.
