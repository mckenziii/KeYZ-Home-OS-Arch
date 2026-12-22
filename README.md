# KeYZ Home OS Arch

**A Linux you can just move into.** KeYZ Home OS is built on Arch Linux and comes
furnished: [KeYZ Browser](https://github.com/mckenziii/KeYZ-Browser), 20 CbK Produxtions
apps, and one matching KeYZ look across four desktops. It runs straight from a USB stick,
and installs with a graphical installer that lets you pick the desktop you want.

By CbK Produxtions.

## What you get

| | |
|---|---|
| 🏠 **Try before you install** | Start any PC from the USB stick and use the full system without touching its disk. Like it? The installer is on the desktop. |
| 🖥️ **Four desktops, one stick** | Cinnamon, KDE Plasma, GNOME and XFCE are all on the image. Try each from the boot menu; the installer keeps the one you pick and removes the rest. |
| 🦊 **KeYZ Browser** | The default browser, built in: themes, a new tab page of its own, Tor windows, a mascot and a mod store. |
| 🧰 **20 CbK Produxtions apps** | Tools for gaming, streaming and everyday use, in their own *CbK Produxtions* folder in the app menu. The list is below. |
| 🎨 **The KeYZ look** | The same dark KeYZ theme on all four desktops, with a boot menu to match. |
| 📦 **Arch underneath** | Underneath it's Arch Linux: `pacman`, the Arch repositories and the Arch Wiki all apply. |
| 🔌 **Works offline** | Installing needs no internet connection. |
| 🪟 **Dual boot** | The KeYZ boot menu finds Windows and lists it next to KeYZ Home OS. |

## Pick your desktop

| Desktop | What it's like | |
|---|---|---|
| **Cinnamon** | Classic taskbar and start menu, like Windows | X11 |
| **KDE Plasma** | Modern, polished, endlessly customizable | Wayland |
| **GNOME** | Clean and focused, with an activities overview | Wayland |
| **XFCE** | Light and fast, good for older PCs | X11 |

On Cinnamon and XFCE (X11) every app feature works fully: the Crosshair and Performance
overlays, global hotkeys and Instant Replay's screen capture. On Plasma and GNOME (Wayland)
those run in a reduced mode.

## The apps

| | |
|---|---|
| **Aim Trainer** | Train your aim with targets, modes and stats |
| **Calculator** | Standard, scientific and programmer calculator |
| **Clipboard Manager** | Keeps your clipboard history, pins and snippets |
| **Crosshair Overlay** | A custom crosshair drawn on top of your games |
| **Game Launcher** | All your games in one library |
| **Game Night Toolkit** | Dice, timers, scoreboards and brackets for game night |
| **Input Tester** | Test your keyboard, mouse and controllers |
| **Instant Replay** | Save the last moments of your screen with a hotkey |
| **Music Player** | Play your music library and playlists |
| **Notepad** | Write and edit text files |
| **Paint** | Draw and paint pictures |
| **Performance Overlay** | CPU, GPU and FPS stats on top of your games |
| **Photo Editor** | Edit, crop and touch up photos |
| **Reaction Tester** | Measure your reaction time |
| **Screenshot Tool** | Take, annotate and share screenshots |
| **Sensitivity Converter** | Convert mouse sensitivity between games |
| **Soundboard** | Play sounds with hotkeys |
| **Speedrun Timer** | A split timer for speedruns |
| **Stream Overlay Kit** | Overlays and widgets for your streams |
| **System Monitor** | See what your PC is doing |

## Download

Get the newest image from **[Releases](https://github.com/mckenziii/KeYZ-Home-OS-Arch/releases/latest)**.

GitHub takes at most 2 GB per file and the image is about 3 GB, so it comes in parts
(`.iso.001`, `.iso.002`). Download every part and the `.sha256` file into one folder, then
join them. Each release's notes have the exact commands for its files; this is what they
look like.

On Windows, in a Command Prompt opened in that folder:

```
copy /b CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso.001 + CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso.002 CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso
certutil -hashfile CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso SHA256
```

On Linux or macOS, in a terminal in that folder:

```
cat CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso.001 CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso.002 > CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso
sha256sum -c CbK_Produxtions_KeYZ_Home_OS_2026.12.22.iso.sha256
```

The checksum has to match the one in the release notes. If it doesn't, a part didn't
download completely: get it again. Once the `.iso` is joined you can delete the parts.

## Put it on a USB stick

You need a 64-bit PC and a USB stick of 8 GB or more. **Everything on the stick is erased.**

- **balenaEtcher:** pick the `.iso`, pick the stick, Flash.
- **Rufus:** pick the `.iso`, and choose *Write in DD Image mode* when asked.
- **Ventoy:** copy the `.iso` onto your Ventoy stick.

Then start the PC from the stick (the boot menu key is often F12, F11, F8 or Esc).
**Turn off Secure Boot** in the PC's firmware settings first: KeYZ Home OS isn't signed.

## The boot menu

| Entry | What it does |
|---|---|
| **Try or install** - Cinnamon / KDE Plasma / GNOME / XFCE | Starts the live desktop you pick. You can try all four. |
| **Safe graphics** | Use this if the screen stays black. |
| **Open-source NVIDIA driver** | For older NVIDIA cards (GTX 900 series and older). |
| **Memory test** | Checks the PC's memory with Memtest86+. |
| **PC firmware settings** | Opens the PC's own setup screen (UEFI PCs only). |

Today's (UEFI) PCs get the graphical KeYZ menu. Old BIOS PCs show a simpler menu with the
same choices. On the live system you are the user `keyz`, with no password.

## Installing

On the live desktop, open **Install KeYZ Home OS** (desktop icon, dock or app menu). The
installer asks for your language, time zone, keyboard and where to install, then shows the
**Desktop** page: pick Cinnamon, KDE Plasma, GNOME or XFCE. Last come your name and password.

**Installing erases the disk or partition you choose. Back up anything you want to keep first.**

When it's done, the installer has:

- removed the desktops you didn't pick, and itself
- kept the NVIDIA driver only if the PC has an NVIDIA graphics card
- kept the virtual-machine helpers (VirtualBox, VMware, QEMU) only inside that kind of VM
- set up the login screen (GNOME's own for GNOME, the KeYZ one for the others)
- set up the KeYZ boot menu, with Windows in it if it found one

## On the installed system

| | |
|---|---|
| **CbK Produxtions apps** | App menu › *CbK Produxtions* (on GNOME, search for "CbK"). The first time you open one it's copied to `~/CbK_Produxtions_Apps/`, so its settings stay next to it. From a terminal: `cbk-app Soundboard`. |
| **KeYZ Browser** | Your default web browser. |
| **Updating the system** | `sudo pacman -Syu` updates everything that comes from Arch Linux. |
| **Updating KeYZ Browser and the apps** | They come with the image: a new KeYZ Home OS release brings new versions. There is no online KeYZ package server yet. |

## Good to know

- **It's a young project.** Expect some rough edges, especially on unusual hardware. If something breaks, open an issue here.
- **Graphics:** drivers for Intel, AMD and NVIDIA are included. Newer NVIDIA cards use NVIDIA's open driver; older ones (GTX 900 series and older) have their own boot menu entry.
- **Wi-Fi, Bluetooth and sound** use NetworkManager, BlueZ and PipeWire.
- **Disks:** it reads and writes Windows drives (NTFS, exFAT), and GParted is included.
- **Virtual machines:** guest tools for QEMU, VirtualBox and VMware are on the image, so it's easy to try in a VM first.

## Credits

Built on [Arch Linux](https://archlinux.org) with archiso. The installer is
[Calamares](https://calamares.io) (GPL-3.0). The KeYZ-Dark theme is
[Orchis](https://github.com/vinceliuice/Orchis-theme) (GPL-3.0), recoloured. KeYZ Browser is
built on Mozilla Firefox (MPL-2.0).

<sub>KeYZ Home OS is an independent project. It isn't affiliated with or endorsed by Arch Linux, Mozilla or the makers of any software it ships. Arch Linux and Firefox are trademarks of their respective owners.</sub>
