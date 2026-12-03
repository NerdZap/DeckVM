# DeckVM ⚡

**Run a real copy of Windows on your Steam Deck, in its own window, with one command.** No Windows PC needed.

DeckVM sets up Windows in a virtual machine on SteamOS, wraps it in a simple app window, and adds guided tools for the jobs that usually need Windows, such as updating an Xbox controller's firmware. It is built and tested on the Steam Deck (LCD and OLED). It is made for tools and light desktop apps, not for games.

[![DeckVM running Windows 11 on a Steam Deck](images/deckvm-ready.webp)](https://nerdzap.com/tools/deckvm/)

## ⬇️ Download and Instructions

The official download page, with the one-line command for your chosen Windows version, is here: **[nerdzap.com/tools/deckvm](https://nerdzap.com/tools/deckvm/)**

Full guide (requirements, controller update steps, USB passthrough, troubleshooting, FAQ): **[DeckVM documentation](https://nerdzap.com/tools/deckvm-info/)**

### Key Features

- **One-command setup:** pick a Windows version, paste one command into Konsole, and DeckVM downloads, installs and starts Windows.
- **Seven Windows choices:** Windows 11 Pro, Windows 11 LTSC, Tiny11, Tiny11 Core, Windows 10 Pro, Windows 10 LTSC and Tiny10.
- **Guided Xbox controller update:** hands your controller to Windows, keeps it attached while it restarts, walks you through Microsoft's Xbox Accessories app, then gives it back to SteamOS.
- **USB passthrough:** give one or more USB devices to Windows from a friendly list, and get them all back when you stop.
- **User mode, not admin:** Windows runs with your normal permissions, so running it does not need your Deck password. The Deck password is only asked for once, when a USB session starts. Windows itself has a separate login (user and password both `deckvm`, shown in DeckVM's Settings).
- **Shared folder:** a folder on your Deck appears in Windows as the `Z:` drive.
- **Reports and self-checks:** one button makes a report for troubleshooting, and a built-in self-test checks DeckVM on your Deck.
- **Clean removal:** delete only the Windows disk, or everything DeckVM added. SteamOS is left untouched.
- **Free:** no sign-up, no limits, no tracking.

### Screenshots

| Give USB devices to Windows | Settings |
| --- | --- |
| ![DeckVM USB devices panel listing a controller and other devices to give to the running Windows](images/deckvm-usb-devices.webp) | ![DeckVM Settings panel with memory, CPU and disk sliders and the Advanced options](images/deckvm-settings.webp) |

### Why it is not for games

Windows in DeckVM has no graphics card. The Deck has a single GPU and SteamOS uses it to draw your screen, so DeckVM does not hand it to Windows. Windows draws everything in software on the Deck's CPU, which is shared with SteamOS and the DeckVM window. That is fine for firmware updaters and light Windows-only apps, but anything graphically busy is slow: in our testing a demanding mobile game used about three to five CPU cores just to draw itself and still stuttered, and more memory or cores did not help. For games, use Steam with Proton, or dual-boot Windows with [WinZapGo](https://github.com/NerdZap/WinZapGo).

### Requirements

A Steam Deck running SteamOS in Desktop Mode, about 40 GB of free space (50 GB or more is safer), 3 to 10 GB of memory to give Windows, and an internet connection for the first setup. KVM, Podman and Python 3.10+ are included in SteamOS. Gaming Mode is not supported yet.

## 🔒 Checking the script

DeckVM is one plain-text bash script (`deckvm.sh`) that you can read before you run it. Its SHA-256 checksum is in [`SHA256SUMS`](SHA256SUMS) and on the [DeckVM page](https://nerdzap.com/tools/deckvm/).

```bash
sha256sum -c SHA256SUMS
```

The 1.0.0 script was scanned on [VirusTotal](https://www.virustotal.com/gui/file/623a667b9a187bff7c311d2a906160e405a1c977751185a18a109a76aa3f33bc): no security vendor flagged it (0 of 61 at the time of scanning).

DeckVM downloads files, asks for administrator rights for USB sessions and talks to USB devices, all on purpose, so shell-script heuristics in online scanners can flag it. Please read it first. It sends no information about you or your Deck to NerdZap. Its window runs on your Deck only (`127.0.0.1`) and is protected by a random token.

## 🛠 Support and Feedback

Found a problem or have an idea? Please open a [GitHub Issue](../../issues). Use the **Report** button inside DeckVM first, and attach the report to your issue so we can see your versions and logs.

## 👨‍💻 For Power Users (Manual Execution)

The website command downloads `deckvm.sh` and runs it for you. To run it yourself:

```bash
bash deckvm.sh --help
bash deckvm.sh --win 11 --ram 6 --disk 64
```

Run it as your normal user, not as root. Options for the Windows version (`--win`), memory (`--ram`), disk size (`--disk`), CPU cores (`--cores`), shortcuts (`--desktop-shortcut`, `--steam-shortcut`), a terminal menu (`--cli`) and removal (`--reset-windows`, `--remove-all`) are listed by `--help`. Check the options carefully before using the removal ones, because they delete data.

## 🙏 Credits

DeckVM stands on a lot of open source work: [dockur/windows](https://github.com/dockur/windows) (MIT), [zedxter/xbox-firmware-linux](https://github.com/zedxter/xbox-firmware-linux) (MIT), QEMU and Linux KVM, Podman, noVNC and [Apache Guacamole](https://guacamole.apache.org/) (Apache-2.0). Tiny11 and Tiny10 are unofficial images by NTDEV, fetched when you pick them.

Windows and the Xbox Accessories app are made and owned by Microsoft. DeckVM downloads Windows from Microsoft and does **not** include or redistribute it.

## ⚖️ Disclaimer

Provided as is, with no warranty. Use it at your own risk. NerdZap is not responsible for data loss or damage to a device, including a controller whose firmware update goes wrong. DeckVM is not affiliated with or endorsed by Microsoft or Valve.

## 📄 MIT license

Released under the [MIT license](LICENSE).

---

[![Buy Me A Beer](https://img.shields.io/badge/Buy_Me_A_Beer-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/nerdzap)
[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe-FF0000?style=for-the-badge&logo=youtube&logoColor=white&labelColor=282828)](https://www.youtube.com/@nerdzap?sub_confirmation=1)
[![Visit NerdZap](https://img.shields.io/badge/Website-NerdZap.com-FF6600?style=for-the-badge&logo=firefoxbrowser&logoColor=white&labelColor=282828)](https://nerdzap.com)
