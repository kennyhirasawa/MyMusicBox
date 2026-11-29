<div align="center">
<img src="webroot/image.jpg" width="240" alt="MyMusicBox"/>
🎵 MyMusicBox
Keeps the music playing. Keeps FPS stable.
<sub>Mobile gaming optimization module · KernelSU (WebUI) · AxManager (plugin) · MediaTek</sub>



</div>
✦ About
MyMusicBox is a redesigned fork of CMD-Tweaks, created by @HoyoSlave.
In Puppet's lore (FNAF), the music box needs to keep playing, otherwise she comes out. The idea here is the same:
the "music" is your performance budget (thermal headroom, battery, and sustained clocks), and the goal is to
never let the device throttle and drop FPS.
Works with root (KernelSU, full WebUI) and without root (AxManager, only available system tweaks).
🎛️ Concept
| Element | What it does |
|---|---|
| Music Box | Real-time "wind-up" meter: with thermal headroom, raises boosts; when it unwinds, eases off before system throttling. |
| Gift Box | Closed mode: idle/balanced, minimum active. |
| Marionette | Extreme mode, with heat and battery consumption warnings. |
| Strings | Each subsystem is a "string". CPU, GPU, and DRAM have tension levels 1 to 3 and react to the wind-up; I/O, Network, and Touch are on/off. Strings without access (non-root) appear cut. |
| Prize Corner (roadmap) | Per-game profiles (Genshin Impact, Wuthering Waves, Zenless Zone Zero…). |
| Give Gifts / Give Life | Pre-game cleanup and one-tap boost during gameplay. |
| 6 AM Report | End-of-session summary: average temperature, wound-up time, and battery consumption. |
> Status (v3.0): the Music Box engine, Strings, capability detector, Give Life / Give Gifts, and the 6 AM report are already implemented. Prize Corner (per-game profiles) is on the roadmap.
> 
✅ What Already Exists
Touch & System (non-root): Touch Boost, 0.5x animations, phantom killer off, 90 Hz lock, Game Mode API.
MediaTek (root): I/O, VM (swappiness/dirty), GPU Boost (GED), GPU Boost (power mode + schedutil),
DRAM/DVFSRC, EAS off, low-latency network (BBR if available), silent kernel log.
Game resolution (experimental): reduced wm size/wm density only while the game is open.
Scan MediaTek / View log: shows which nodes your kernel has and what was applied.
Every feature is reverted when turned off and upon module removal.
Kernel tweaks only run with root and only touch nodes that exist on the device.
🧠 How the Engine Works
When opening a game from the list, loop.sh starts other/musicbox.sh. Every 3 seconds it reads the temperature (thermal zones
or, without access, the battery) and calculates the wind-up from 0 to 100 relative to the temperature limit (default 46 °C):
 * Fully wound (≥ 60): raises the strings (CPU clock floor, GPU boost, DRAM if enabled).
 * Steady music: maintains a light floor.
 * Unwinding (≤ 20): lowers the clock ceiling to 85% before system throttling, to prevent sudden FPS drops.
Everything the engine alters is saved and restored upon closing the game, switching modes, and uninstalling.
The "6 AM" report is saved at the end of each session lasting 30 seconds or more.
🗺️ Roadmap
 * [x] Adaptive Music Box engine (real-time thermal wind-up)
 * [x] Capability detection (caps.sh) and UI with cut/active Strings
 * [x] "6 AM" session report
 * [ ] Prize Corner: automatic per-game profiles
 * [ ] WebUI reading everything from state.json (currently only the Music Box tab)
 * [ ] Aggressive tweaks (clearing system app data) as opt-in
📲 Installation
KernelSU: Modules → Install from storage → select the .zip → reboot.
AxManager: Plugins → Install → select the .zip (non-root tweaks only).
Configuration: /storage/emulated/0/Android/media/.sosp/settings.ini
⚠️ Warning
DRAM/DVFSRC, CPU Boost, and the extreme profile increase temperature and battery consumption.
Use at your own risk. Testado no Galaxy A17 4G (Helio G99); otros aparelhos podem se comportar diferente.
🙏 Credits
This project only exists thanks to @HoyoSlave, creator of CMD-Tweaks.
The original idea, structure, and codebase (performance profiles, game/daily mode loop, profiler,
thermal management, and WebUI) are theirs. This fork adds the redesign, touch and MediaTek extras, and the Music Box concept.
 * 📢 Author's Telegram: https://t.me/HoyoSlave
 * 💬 Original project group: https://t.me/S_O_S_P
 * 🌐 Website: https://hoyoslave.github.io
 * 🔗 Original CMD-Tweaks repository: https://github.com/HoyoSlave/CMD-Tweaks
 * Credit also goes to @Rem01Gaming in profiler.sh, kept in the original file.
Fork and tweaks: @marklilly
📄 License
Mantenha a licença do projeto original. Antes de publicar, confira o arquivo LICENSE do CMD-Tweaks e
use a mesma licença (ou uma compatível) neste repositório.
