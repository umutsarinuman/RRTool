# RRTool — ROB RUN External Overlay

External ESP overlay and aim assist for **ROB RUN** (build 26549963).  
Reads game memory through a kernel driver — no injection, no modification of game files.

## Requirements

- **Windows 10/11 x64**
- **Memory Integrity (HVCI) OFF** — Settings → Privacy & Security → Windows Security → Device Security → Core Isolation → Memory Integrity → Off. Reboot after changing.
- **WebView2 Runtime** — usually pre-installed on Windows 11. If the menu doesn't open, install it from [Microsoft](https://developer.microsoft.com/en-us/microsoft-edge/webview2/).
- **ROB RUN** must be running (or the overlay waits for it).

## Quick Start (AIO — recommended)

1. Extract the entire folder somewhere (Desktop, Documents, wherever).
2. Start **ROB RUN** and get to the main menu.
3. Run **`RobRunAIO.exe`** as Administrator.
4. Done. The AIO maps the driver, waits for the game, and starts the overlay automatically.

The overlay is hidden from Task Manager by default (masquerade). It closes when you close the game.

## Controls

| Key | Action |
|-----|--------|
| **F1** | Open/close settings menu |
| **Insert** | Toggle overlay on/off |
| **End** | Quit the overlay |
| **Alt** (default) | Hold for aim assist (rebindable in menu) |

All settings are saved to `CoreRR.cfg` next to the exe.

## Manual Start (advanced)

If you prefer to map the driver yourself:

1. Run **`MAP-DRIVER.bat`** once per boot (requires admin elevation).
2. Start the game.
3. Run **`START.bat`**.

## Files

| File | What it does |
|------|-------------|
| `RobRunAIO.exe` | All-in-one launcher: maps driver + starts overlay |
| `RobRunAIO.ini` | Launcher settings (delay, timeouts, masquerade) |
| `RobRunPort.exe` | The overlay itself |
| `WebView2Loader.dll` | Required runtime dependency for the settings menu |
| `driver.sys` | Kernel driver (memory read transport) |
| `kd2.exe` | Kernel mapper |
| `kd2.cfg` | Mapper settings |
| `MAP-DRIVER.bat` | Manual driver mapping |
| `START.bat` | Manual overlay start (driver must be mapped first) |
| `OFFSETS.bat` | Live offset probe (dumps current field tables) |

## Troubleshooting

- **"VBS/Hyper-V detected"** — If you use WSL2 or Docker but HVCI is off, edit `RobRunAIO.ini` and set `ignore_vbs=1` (already set by default).
- **Overlay says "Waiting for game"** — Start ROB RUN first, or wait. The overlay attaches once the game reaches the main menu.
- **Menu doesn't open (F1)** — Install the WebView2 Runtime (link above).
- **Driver won't map** — Make sure Memory Integrity is OFF and reboot. Run `MAP-DRIVER.bat` as admin.
- **Game updated** — Offsets need to be re-dumped for the new build. Run `OFFSETS.bat` to check if current offsets still match.

## Disclaimer

Use at your own risk. This is an external memory reader for educational purposes.
