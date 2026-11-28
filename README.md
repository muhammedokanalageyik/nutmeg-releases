# Nutmeg 🐿️

**A tiny squirrel in your Mac's menu bar or your Windows tray that watches memory and disk, tells you *why* your computer is slow, and cleans up safely.**

[Türkçe](README.tr.md) · [macOS](#install-on-macos) · [Windows](#install-on-windows)

<p align="center"><img src="Assets/demo.gif" width="520" alt="Nutmeg demo: relaxed, sweating, panicking, sweeping, sleepy"></p>

## Why

My MacBook kept killing apps with "Your system has run out of application memory". Activity Monitor showed numbers, but not the cause:
the disk was 97% full, so **swap couldn't grow**, so when RAM overflowed macOS started killing processes.
Windows has the same trap: a full disk stops the **page file** from growing, and you get "Your computer is low on memory".
Tools that show RAM *or* disk don't connect those dots. Nutmeg watches **memory, swap / page file and disk together** and says it in plain words,
*before* apps start getting closed.

## What it does

- **A mood you can see**: relaxed, sweating, panicking, sweeping, hibernating, in the menu bar / tray.
  Optional **desktop squirrel** you can drag around; it speaks up in a bubble when things get worse.
- **Per-app memory** (Chrome's 20 helpers count as one line) with one-click *polite* quit.
- Reacts instantly to the system's **low-memory signal**, no polling delay.
- **Who filled my disk?** A daily size snapshot of your home folder shows what grew this week.
- **Who crashed it?** Reads the system's low-memory reports: when apps were killed, and who was the biggest.
- **Preview-first cleanup**: see every item and its size, untick what you want to keep, optionally move to Trash / Recycle Bin.
  Caches are pre-selected; big things like simulators or old `node_modules` are only *suggested*.
- **CLI + MCP server**: let an AI agent like Claude Code answer "why is my computer slow?" and clean up with your approval.
- Small and native: Swift on macOS, .NET on Windows, no Electron. Turkish and English UI.

| | macOS | Windows |
|---|---|---|
| Lives in | Menu bar | System tray |
| "Out of memory" signal | Memory pressure + swap | Commit charge + page file |
| Crash history | JetsamEvent reports | Event Log, Resource-Exhaustion-Detector (ID 2004) |
| Desktop squirrel | ✓ | ✓ |
| Light / dark | Follows macOS | Follows Windows |
| Cleanup goes to | Deleted, or Trash | Recycle Bin by default |
| Weekly summary · Claude Code skill | ✓ | – |
| CLI | `nutmeg` | `nutmeg-cli.exe` |

## Install on macOS

> **First launch:** Nutmeg isn't notarized by Apple yet, so macOS says it *"could not verify Nutmeg is free of malware"*.
> That's the standard warning for apps from developers outside Apple's paid program, not a detection. To open it:
> 1. Click **Done** (not *Move to Trash*).
> 2. **System Settings → Privacy & Security**, scroll down → **Open Anyway** next to Nutmeg, confirm with your password.
>
> Or in Terminal: `xattr -dr com.apple.quarantine /Applications/Nutmeg.app`. (Homebrew installs get the same prompt.)

**Homebrew**:
```sh
brew tap muhammedokanalageyik/tap
brew trust muhammedokanalageyik/tap        # Homebrew asks you to trust third-party taps once
brew install --cask nutmeg
```
Or download the `.dmg` from [Releases](https://github.com/muhammedokanalageyik/nutmeg-releases/releases/tag/v0.4.0).
Requires macOS 14 Sonoma or later (universal: Apple silicon + Intel).

## Install on Windows

1. Download from [Releases](https://github.com/muhammedokanalageyik/nutmeg-releases/releases/tag/windows-v0.2.0):
   `Nutmeg-windows-x64` for Intel/AMD, `-arm64` for Snapdragon/ARM
   (Settings → System → About → *System type*).
2. The zip already contains a `Nutmeg\` folder, so extract it into a **parent** folder
   (e.g. `C:\Users\<you>\Apps` → `C:\Users\<you>\Apps\Nutmeg\Nutmeg.exe`). No .NET install needed.
3. Run `Nutmeg.exe`. It isn't signed yet, so SmartScreen may warn: *More info → Run anyway*.
   A Start menu shortcut is added on first launch.
4. Click the squirrel in the tray. **⚙ Settings** has the desktop squirrel, *Start with Windows* and the language.

Or, from PowerShell:
```powershell
$arch = if ($env:PROCESSOR_ARCHITECTURE -eq 'ARM64') {'arm64'} else {'x64'}
Invoke-WebRequest "https://github.com/muhammedokanalageyik/nutmeg-releases/releases/download/windows-v0.2.0/Nutmeg-windows-$arch-0.2.0.zip" -OutFile "$env:TEMP\nutmeg.zip"
Expand-Archive "$env:TEMP\nutmeg.zip" "$env:LOCALAPPDATA\Programs" -Force
Start-Process "$env:LOCALAPPDATA\Programs\Nutmeg\Nutmeg.exe"
```
Windows 10/11. Found a problem? Please open an issue.

## CLI

Same commands on both systems; only the program name differs (`nutmeg` on macOS, `nutmeg-cli.exe` on Windows).
```sh
nutmeg durum            # status + warnings        (status)
nutmeg buyume 7         # what grew in 7 days      (growth)
nutmeg cokmeler         # memory crash history     (crashes)
nutmeg ozet             # weekly summary, macOS    (summary)
nutmeg temizle          # cleanup preview, deletes nothing
nutmeg temizle --onay [--dahil=rule-id,…]          # clean
```
- macOS deletes by default, add `--cop` to move to Trash. Windows uses the Recycle Bin by default, add `--kalici` to delete permanently.
- Commands are Turkish words; output follows your system language (`NUTMEG_LANG=en` or `tr` to force it).

## Use it from Claude Code (MCP)

```sh
# macOS
claude mcp add nutmeg --scope user -- ~/Applications/Nutmeg.app/Contents/Resources/nutmeg mcp
```
```powershell
# Windows
claude mcp add nutmeg --scope user -- "$env:LOCALAPPDATA\Programs\Nutmeg\nutmeg-cli.exe" mcp
```
Tools: `durum`, `en_cok_ram`, `disk_buyumesi`, `cokme_gecmisi`, `temizlik_onizle`, `temizle(onay, dahil, …)`, plus `haftalik_ozet` on macOS.
Cleaning only happens with `onay: true`, i.e. after you've seen the preview and said yes.

## Windows extras

- `%LOCALAPPDATA%\Nutmeg\ayarlar.json` → `"Korunan": ["java", "node"]` hides warnings and the quit button for those processes.
- Console apps (java, python, cmd…) never get a quit button, because closing them skips "save?".
- `Nutmeg.exe --panel` / `--temizlik` open the panel or the cleanup window right away.
- `NUTMEG_TEMA=acik|koyu` forces the light or dark theme.
- Log: `%LOCALAPPDATA%\Nutmeg\nutmeg.log`.

## License

Free to download and use. Nutmeg is closed source from v0.5; a Pro tier is on the way.
Bugs and ideas: [Issues](https://github.com/muhammedokanalageyik/nutmeg-releases/issues).
