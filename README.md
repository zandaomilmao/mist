# Mist

**A Hyprland-style desktop shell for Windows 11.** Mist replaces the taskbar, Start, the control center, notifications and Alt+Tab with its own, and adds a set of apps that share one glassy look: Files, Settings, Task Manager, Notepad, a terminal, Mistune (music) and Mistory (AI chat).

### [⬇ Download Mist for Windows (x64)](https://github.com/zandaomilmao/mist/releases/latest/download/Mist.zip)

Always the newest release. All versions and release notes: [Releases](https://github.com/zandaomilmao/mist/releases).

---

## Install

1. **Download** `Mist.zip` with the button above.
2. **Unzip** it into a folder that will stay put, for example `C:\Users\<you>\Apps\Mist`.
3. **Run `Mist.exe`.** Windows' own taskbar steps aside and Mist's bars appear.

Nothing else to install: .NET is included. Windows 11, 64-bit.

**Start Mist with Windows:** run this once from the Mist folder:

```
Mist.exe --install-autostart
```

Undo it with `Mist.exe --remove-autostart`.

**Updates** install themselves: Mist checks this page, downloads the new version in the background and asks you to restart it. You can roll back to the previous version from the update window.

**Exit:** right-click the taskbar → **Exit Mist**. Windows' own taskbar comes back. If Mist ever crashes, its watchdog puts Windows' taskbar back too.

## What's inside

| | |
|---|---|
| **Taskbar and status bar** | Dock or full bar on any edge, a Hyprland-style top bar with workspaces, window title, now playing, weather and clock; bars on every monitor; transparent or tinted. |
| **Start** | Apps, search, a dashboard with weather, calendar and system stats, synced lyrics. |
| **Control center** | Wi-Fi, Bluetooth, sound, brightness, notifications and Focus as tiles you can move and resize, plus a widget gallery. |
| **Files** | Tabs, Quick access shared with Explorer, real Windows icons, big previews, Windows' full right-click menu. |
| **Task Manager** | Cards for CPU, memory, GPU, disks and network with the busiest apps, a process list with icons, startup apps and services. |
| **Mistune** | A music player: YouTube Music, YouTube and SoundCloud, playlist import from Spotify, Apple Music and Deezer, synced lyrics, equaliser, beat-matched smart mixes. Needs yt-dlp and FFmpeg (below). |
| **Mistory** | Chat with Claude Code, Codex or DeepSeek in one window, with shared memory. |
| **Make it yours** | Themes (including a light one), colours, transparency, icon styles and icon packs, picture/GIF/video wallpapers, menus with icons. |

### For Mistune

Mistune plays music through two free tools. Install them once from a terminal:

```
winget install yt-dlp.yt-dlp Gyan.FFmpeg
```

## Good to know

- **Lightweight:** Mist shows its taskbar in about half a second after start and uses around 100 MB.
- **Your data stays on your PC.** No accounts, no telemetry. Settings live in `%APPDATA%\Mist`, logs and caches in `%LOCALAPPDATA%\Mist`.
- **Uninstall:** exit Mist, run `Mist.exe --remove-autostart` if you turned autostart on, then delete the Mist folder (and `%APPDATA%\Mist` / `%LOCALAPPDATA%\Mist` for your settings).
- **Something wrong?** The log at `%LOCALAPPDATA%\Mist\mist.log` says what happened; attach it when you report a problem.

Mist is a personal project. Source is not published; releases are.
