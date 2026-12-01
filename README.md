<div align="center">

<img src="icon.png" width="96" alt="Spectra Wobble icon" />

# Spectra Wobble

**Window effects for Windows 11 — wobbly windows, genie, paper plane, burn, shatter and more.**
**Built in Rust. Ultra-lightweight. No injection. No DLLs in other programs. No system files patched.**

[⬇ Download the latest installer](../../releases/latest) · [🇧🇷 Leia em português](README.pt-BR.md) · [🐞 Report a problem](../../issues)

<!-- ⚠️ REPLACE WITH YOUR GIFS: A wobbly drag, a genie minimize, and a shatter close sell the app in 5 seconds. -->
<!-- <img src="demo-wobble.gif" width="400" alt="Wobbly effect" /> <img src="demo-shatter.gif" width="400" alt="Shatter effect" /> -->

</div>

---

## What is it?

Spectra Wobble gives your windows the kind of animations you may know from KDE Plasma, macOS and Compiz: they wobble like jelly when you drag them, fold into a paper plane when you minimize, crack like glass when you close, and much more.

It runs as a normal, lightweight tray app. Everything is drawn on the GPU (Direct3D 11 + DirectComposition) in its own transparent window, on top of your real windows.

## 🚀 Why Spectra Wobble? (Highlights)

*   **Ultra-Lightweight & Fast:** Written 100% from scratch in **Rust**. It consumes only **~23 MB of RAM** and nearly **0% CPU** in idle (unlike competitors that use over 1 GB). 
*   **Buttery Smooth (360Hz Ready):** Experience zero stutter. The animations are incredibly fluid and sync perfectly with high refresh rate monitors, up to 360Hz.
*   **Anti-Cheat Safe:** Because it doesn't inject DLLs or modify system processes, it is **100% safe to run alongside games** with strict anti-cheat systems (like Vanguard, Easy Anti-Cheat, etc.).
*   **Deep Customization:** Tweak the physics of every effect with precision sliders (stiffness, damping, waves, etc.) and save your own presets.
*   **Multi-Monitor Magic:** Drag a window on Monitor 2 and click minimize on Monitor 1. The app calculates the route and flies the window to the correct taskbar icon on the correct monitor.

## What makes it different

Most tools that change how Windows animates windows work by **injecting code into Explorer, DWM or other programs**, or by patching system components. That is powerful, but it is also fragile and invasive.

Spectra Wobble takes another route:

- **It injects nothing.** No DLLs are loaded into other processes, no remote threads, no memory writes into other programs.
- **It does not touch Explorer or the DWM** and it does not modify system files, drivers or services.
- **It draws everything itself.** It takes a picture of the window and animates that picture in its own overlay, using only public, documented Windows APIs (Windows Graphics Capture, DirectComposition, UI Automation, WinEvent hooks).
- **No network access.** The app never connects to the internet. The only links in it (donations) just open your browser.

### Built to last across Windows updates

Because it doesn't hook or patch anything inside Windows and relies on documented APIs, Spectra Wobble is designed to be much less exposed to breaking when Windows updates. No tool can promise it will never break, and a few details do depend on how Windows behaves — for example, finding the exact taskbar button for the Genie effect reads the taskbar through UI Automation. If that ever changes, the effect falls back to the center of the taskbar instead of failing.

### Transparent about what it *does* do

Being non-injecting doesn't mean being invisible, so here is exactly what the app does:

- Uses **low-level mouse and keyboard hooks that run inside its own process** to notice clicks on window buttons (close, minimize, maximize), double-clicks on title bars and Alt+F4. The keyboard hook only reacts to **Alt+F4** and passes every other key through. Nothing is recorded or stored.
- **Takes a picture of a window** (PrintWindow / Windows Graphics Capture) right before an effect plays.
- While an effect plays, the real window is **temporarily made almost transparent** (and the native Windows animation for that window is switched off) so only the animated copy is visible. Everything is restored when the effect ends and when the app exits.
- Reads the **taskbar buttons** through UI Automation to know where to send a minimized window.

## Effects

| Action | Effects |
|---|---|
| **Drag** | Wobbly windows · 3D Card (tilts with speed) · Ghost trail · Ripple on release |
| **Minimize** | Genie · Squash · Liquid wave suction · Jump (bounces to the taskbar icon) · Paper plane |
| **Restore from minimized** | The same five, played in reverse from the taskbar icon |
| **Maximize / restore** | Expand · Genie |
| **Open** | Pop · Fade in · Rise · Glass reassembling · Materialize (dust gathers into the window) · Genie |
| **Close** | Explode · Shattered glass (with sound) · CRT TV turning off · Disintegrate · Burn · Melt · Fade · Glide |

Every action can also be set to **None**, which keeps the normal Windows animation.

## Features

- **Live content while dragging and opening** — the window keeps updating during the effect instead of freezing (videos keep playing seamlessly).
- **Presets** — Spectra, macOS, KDE Plasma, Jelly, Quick and subtle, Over the top, All off — plus your own saved presets.
- **Fine tuning for each effect** — duration, strength, physics (stiffness, waves, damping), glass cracks, dust size, fire and sparks, jump height and bounces, and more.
- **Sound for the glass effects** (can be turned off, with volume control and a test button).
- **Smart targeting** — minimize and restore effects land on the real taskbar button of the app, on the right monitor and with the taskbar on any edge.
- **Works with** mouse clicks on title bar buttons, double-click on the title bar and Alt+F4.
- **Per-app ignore list** — keep any program out of the effects.
- **Multi-monitor and high-DPI aware.**
- **Windows shadow and accent border** are reproduced during effects (optional).
- **English and Portuguese** interface (automatic, or your choice), tray menu, optional start with Windows.
- Settings are stored in plain text (`%APPDATA%\SpectraWobble\config.ini`).

## Install

1. Download `SpectraWobble_Setup_x.y.z.exe` from the [**Releases**](../../releases/latest) page.
2. Run it and follow the wizard (English or Portuguese, depending on your Windows).
3. Right-click the tray icon for the menu, or click it to open **Settings**.

The installer only puts the program, its icon and the license files in `Program Files`, creates Start menu shortcuts and an entry in *Installed apps*. No drivers, no services. Uninstall from *Settings → Apps* and choose whether to keep your settings.

> **Windows SmartScreen:** the installer is not code-signed yet, so Windows may say *"Windows protected your PC"*. Click **More info → Run anyway**. You can check the file against the **SHA-256** published in each release.

**SHA-256:** see the release notes.

## Requirements

- **Windows 11** (build 22000 or newer), 64-bit. Windows 10 is not officially supported; the installer will warn you.
- A GPU that supports Direct3D 11 (any recent PC).
- Apps running **as administrator** only get effects if Spectra Wobble is also run as administrator.

## Known limitations

- Some effects only trigger for actions the app can see: clicks on the window buttons, double-click on the title bar and Alt+F4. Keyboard shortcuts such as Win+Arrow keep the normal Windows animation.
- Windows Store (UWP) apps such as Calculator don't get the **Open** effect; the other effects work.
- While an Open effect plays, the area behind the new window is frozen for about a second.
- Dragging a window into a snap layout or resizing it cancels the drag effect.
- Full-screen windows (games, virtual machines, remote desktop) are left alone on purpose for Alt+F4 handling and the Open effect.

## Feedback

This is an early public release and your feedback is gold. When you [open an issue](../../issues), please tell me:

- Spectra Wobble version (Settings → About) and Windows version
- Your GPU, number of monitors and display scaling (100%, 125%, 150%…)
- Which effect and which program were involved
- What you expected and what happened (a short screen recording helps a lot)
- **If possible, attach your `config.ini` file (found in `%APPDATA%\SpectraWobble\`). It helps me reproduce the exact physics settings you were using.**

## Support the project

Spectra Wobble is free to use. If you enjoy it, you can support its development:

- [PayPal](https://www.paypal.com/donate/?business=spectra.sergiotech%40gmail.com&no_recurring=0&currency_code=USD)

## License

Spectra Wobble is proprietary software, © 2026 Sergio Crivelin (Sergio Tech). All rights reserved. The source code is not published. You may install and use the program for personal use as distributed here — see [LICENSE.txt](LICENSE.txt). It includes open-source components under their own licenses — see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Windows is a registered trademark of Microsoft Corporation. Spectra Wobble is not affiliated with or endorsed by Microsoft.
