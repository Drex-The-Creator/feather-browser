# Feather

A very lightweight web browser in black and purple. Version 1.4.0.

It has tabs, bookmarks, ad and tracker blocking, a pop-up blocker, tabs that go to sleep when you're not using them, and a cleaned-up dark Google. Feather uses the web engine your system already has, so the app itself is tiny.

## Download

Get the newest version, **1.4.0**, from [`versions/v1.4.0`](versions/v1.4.0):

| System | File |
| --- | --- |
| Ubuntu 22.04+, Debian 12+ (Intel/AMD) | [`feather-browser_1.4.0_amd64.deb`](versions/v1.4.0/Linux/feather-browser_1.4.0_amd64.deb) |
| Ubuntu 22.04+, Debian 12+ (ARM) | [`feather-browser_1.4.0_arm64.deb`](versions/v1.4.0/Linux/feather-browser_1.4.0_arm64.deb) |
| Other Linux | [`.tar.gz` files](versions/v1.4.0/Linux) |
| Windows 10/11 | [`Feather-1.4.0-Setup-x64.exe`](versions/v1.4.0/Windows/Feather-1.4.0-Setup-x64.exe) |
| Windows, 32-bit | [`Feather-1.4.0-Setup-x86.exe`](versions/v1.4.0/Windows/Feather-1.4.0-Setup-x86.exe) |
| Windows, no install | [`portable` zips](versions/v1.4.0/Windows) |
| macOS 12+ (Intel and Apple chips) | [`Feather-1.4.0-mac.zip`](versions/v1.4.0/MacOS/Feather-1.4.0-mac.zip) (builds the app on your Mac), or the `.dmg` from Actions |

The Windows and Mac versions are in beta: they haven't been tested on real computers yet.

**Linux:** `sudo apt install ./feather-browser_1.4.0_amd64.deb`

**Windows:** the app isn't signed, so Windows may warn you. Click **More info**, then **Run anyway**.

**Mac:** the app isn't signed with an Apple account. If the `.dmg` version is blocked, go to System Settings > Privacy & Security and click **Open Anyway**.

## All versions

| Version | What changed |
| --- | --- |
| [1.4.0](versions/v1.4.0) | [Cleaner Google](versions/v1.4.0/CHANGELOG.md) |
| [1.3.1](versions/v1.3.1) | [Dark Google](versions/v1.3.1/CHANGELOG.md) |
| [1.3.0](versions/v1.3.0) | [Black and purple](versions/v1.3.0/CHANGELOG.md) |
| [1.2.0](versions/v1.2.0) | [Folders](versions/v1.2.0/CHANGELOG.md) |
| [1.1.0](versions/v1.1.0) | [New tab buttons](versions/v1.1.0/CHANGELOG.md) |
| [1.0.0](versions/v1.0.0) | [First version](versions/v1.0.0/CHANGELOG.md) |

The full list is in [CHANGELOG.md](CHANGELOG.md).

## Shortcuts

On a Mac, use Cmd instead of Ctrl (except Ctrl+Tab).

| Keys | What it does |
| --- | --- |
| Ctrl+T / Ctrl+W | New tab / close tab |
| Ctrl+Shift+T | Reopen the last closed tab |
| Ctrl+Tab, Ctrl+1 to 9 | Switch tabs |
| Ctrl+L | Address bar |
| Ctrl+D | Bookmark |
| Ctrl+F | Find in page |

## Change it

The newest code is in [`source`](source). Older code is in each version's folder. Each system has one code file. The name, colors, search engine, blocked sites and new tab buttons are at the top.

- **Linux:** `source/Linux/feather.c`, then run `build-deb.sh`
- **Windows:** `source/Windows/Feather.cs`, then run `build.bat`
- **Mac:** `source/MacOS/main.m`, then run `build.command`

## Credits

Linux and Mac use WebKit. Windows uses Microsoft Edge WebView2; the WebView2 `.dll` files are (c) Microsoft Corporation, from the [WebView2 SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2).
