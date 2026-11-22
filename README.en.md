# Whirlpool YU-RIS JoyFix

[中文说明](README.md)

A lightweight Windows patcher that fixes **sustained menu, transition, and frame stutter** in selected **Whirlpool visual novels built on older 32-bit YU-RIS engines** when no physical controller is connected.

### How It Works

Some older YU-RIS games continuously poll Windows for joystick status while running. On certain systems without a gamepad attached, this polling loop consumes excessive CPU time and causes noticeable stuttering.

This tool patches a tiny routine directly into the game executable (`.exe`) so the game receives an immediate **neutral, connected joystick response** (`winmm!joyGetPosEx`), stopping the polling bottleneck without installing any virtual controller drivers or modifying save files.

> [!WARNING]
> **Please read before using:**
> - This is a personal research and learning project built via AI-assisted vibe coding and has not undergone exhaustive QA testing. **Use at your own risk and verify the results yourself.**
> - **Always make your own manual backup of the game executable and save files first.** The tool's automatic backup is for convenient restoration and should not replace your own backup.
> - **Physical controller input through the patched path will be disabled** (keyboard and mouse controls remain unaffected).
> - Compatibility is not guaranteed across all Whirlpool releases or YU-RIS games from other publishers.

---

## Quick Start (No Python Required)

1. Download `Whirlpool-YURIS-JoyFix-windows-x64.zip` from the **[Releases](https://github.com/perciya513/whirlpool-yuris-joyfix/releases)** page and extract it.
2. **Close the game**, then manually back up the game executable (`.exe`) and your save files.
3. Run `Whirlpool-YURIS-JoyFix.exe` and select the game's main `.exe` (note: the GUI is currently in Chinese).
4. Click **只检查兼容性** (*Check Compatibility*) first; once confirmed, click **安装补丁** (*Install Patch*).
5. Launch the game and verify that menus and transitions run smoothly.

---

## Tested Titles

| Game | Executable | Result |
| --- | --- | --- |
| pieces / 候鸟的梦 | `pieces_chs.exe` | Runtime verified: smooth menus & transitions, normal keyboard/mouse input, install & restore verified |
| Pieces 揺り籠のカナリア | `pieces_canary.exe` | Runtime verified: signature matched, install & restore verified, runs normally after patching |
| Slobbish Dragon Princess | `drapri.exe` | Runtime verified: signature matched, install & restore verified, runs normally after patching |

> Game builds and translation patches vary—always rely on the compatibility check first. Passing the check confirms a structural code match, not a full playthrough test. See [Technical Notes](docs/TECHNICAL.md) for patch details and SHA-256 hashes.

---

## Restoring the Original Executable

During installation, the tool creates two files alongside the game executable—please keep them if you plan to uninstall later:

- `<game>.exe.joyfix-original.bak` (original executable backup)
- `<game>.exe.joyfix.json` (patch metadata and checksums)

**To restore**: close the game → open the tool and select the same `.exe` → click **恢复原程序** (*Restore Original*).  
SHA-256 checksums are verified before and after restoration. If the executable was later updated or modified by another patch, the tool refuses to overwrite it.

---

## Running from Source

Requires Python 3.11+:

```powershell
py -3.11 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt

# Launch GUI
.venv\Scripts\python -m yuris_joyfix

# Or use CLI (scan / install / restore)
.venv\Scripts\python -m yuris_joyfix scan "D:\Games\Example\game.exe"
.venv\Scripts\python -m yuris_joyfix install "D:\Games\Example\game.exe"
.venv\Scripts\python -m yuris_joyfix restore "D:\Games\Example\game.exe"
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for development, testing, and build instructions.

---

## License & Disclaimer

- Source code is licensed under the [MIT License](LICENSE); third-party dependencies follow their respective licenses.
- This repository distributes no game executables, assets, or save files, and is unaffiliated with Whirlpool or YU-RIS.
- The author assumes no liability for any damage or loss resulting from use of this tool.
