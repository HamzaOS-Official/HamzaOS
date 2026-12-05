# HamzaOS: how it works, how to install it, and what it needs

**By Hamza Jabbar Hussein Al-Bajlan**

I started working on HamzaOS in 2023, and I am still developing it today. It is a complete operating system with its own kernel
written from scratch — not a modified Linux or Windows. This article explains how it works, how to install it step by step,
how it updates itself, its keyboard shortcuts, and what a computer needs to run it.

## 1. How the system works

When the computer starts, these stages happen:

1. **Boot:** the computer's UEFI firmware reads the HamzaOS boot loader from the USB stick or the internal disk.
2. **Kernel load:** the boot loader loads the kernel into memory and hands it the processor.
3. **Seal check:** the kernel checks the system's digital signature (named HamzaJabbarH101OS) to know whether the copy is official or was changed.
4. **Hardware start:** the kernel starts all CPU cores, organizes and protects memory, then starts the drivers for disks, USB, keyboard, mouse, network and sound.
5. **Hamza Guard:** checks the system files, detects any tampering and repairs it.
6. **Desktop:** the interface appears in Arabic or English, and programs can be opened.

Every program runs in its own isolated memory. If it crashes, it is stopped on its own, the system keeps running, and a detailed error report is written.

## 2. How to install

### Step 1: Prepare a USB stick (on a Windows PC)
1. Download the system file from the releases page on GitHub and unzip it to get a file ending in `.img`.
2. Open **Rufus** and pick a USB stick of 4 GB or more. **Warning:** everything on it will be erased.
3. Press **SELECT**, choose the `.img` file, then **START**, and pick **DD Image** if asked.

### Step 2: Run from the USB stick
1. Plug the stick into the computer you want to try the system on, and restart it.
2. Open the boot menu (usually F9, F12 or Esc depending on the computer) and choose the USB stick in UEFI mode.
3. The system now runs from the stick without touching the internal disk. Open the **Terminal** and type `uname` to see the version.

### Step 3: Install on the internal disk from the terminal (first time)
**Important:** installing erases the chosen disk completely, including Windows and all files. Copy your important files first.

After booting from the USB stick, open the terminal and type these commands in order:

| What you type | What happens |
|---|---|
| `install-os` | Lists the disks you can install on, numbered 1, 2, ... |
| `install-os 1` | Shows disk 1 and what will be erased; nothing changes yet. |
| `install-os 1 ERASE` | Starts the install: erases the disk, copies the system and checks its seal. Do not turn the computer off until it finishes. |

The word `ERASE` is required on purpose, so no disk is erased by mistake. There is also an **Install** app on the desktop that does the same with windows.

When the install finishes, remove the USB stick and restart: HamzaOS boots from the internal disk.

### Step 4: How the system updates itself
When a new release comes out:
1. Write the new release to a USB stick with Rufus, as in step 1.
2. Plug in the stick while the system is running from the internal disk.
3. A **"HamzaOS update"** window shows the version on the stick and the current one. Press **"Update now"**.

The system checks the new release's seal first and refuses any unsealed copy. Then it reads only the parts that changed,
so the update is fast, keeps the user's files, and restarts on its own.

You can also update from the terminal: `update` shows what will happen, and `update yes` does it.

## 3. Keyboard shortcuts

**Windows key (Win):**

| Shortcut | What it does |
|---|---|
| `Win` alone | Opens or closes the app menu |
| `Win + E` | Opens the file manager |
| `Win + T` | Opens the terminal |
| `Win + I` | Opens settings |
| `Win + M` | Opens the system monitor |
| `Win + L` | Locks the screen |
| `Win + D` | Shows the desktop by minimizing all windows; press again to bring them back |
| `Win + ←` | Snaps the window to the left half of the screen |
| `Win + →` | Snaps the window to the right half of the screen |
| `Win + ↑` | Maximizes the window |
| `Win + ↓` | Restores a maximized window, or minimizes it |

**General shortcuts:**

| Shortcut | What it does |
|---|---|
| `Print Screen` | Takes a screenshot and saves it in the Pictures folder |
| `Alt + Shift` | Switches the typing language between Arabic and English |
| `Ctrl + +` and `Ctrl + -` | Makes text bigger or smaller |
| `Ctrl + 0` | Resets the text size |

**In the file manager:**

| Shortcut | What it does |
|---|---|
| `Ctrl + T` | Opens a new tab |
| `Ctrl + W` | Closes the current tab |
| `Tab` | Moves to the next tab |

**In the image viewer:** arrows for previous and next picture, `+` and `-` to zoom, `F` to fit the window, `1` for real size.

You can also drag a window to a screen edge to snap it.

## 4. Useful terminal commands

| Command | What it does |
|---|---|
| `help` | Lists the commands |
| `uname` | Shows the system name and version |
| `verify` | Shows the seal state: official, test build, or unofficial |
| `guard scan` | Checks system files for tampering |
| `guard repair` | Repairs files that were changed |
| `screenshot` | Takes a screenshot |
| `zip` and `unzip` | Compress and extract files |
| `backup` | Makes a backup of your files now |
| `disks` | Lists connected disks |
| `usb` | Lists connected USB devices |

## 5. Specifications

**What the computer needs:**
- A 64-bit x86-64 processor (Intel or AMD).
- UEFI boot.
- Memory: tested with 2 GB of RAM or more.
- A USB stick of 4 GB or more for installing.

**What the system contains:**
- **Kernel:** 64-bit, written in C and Assembly, running on all CPU cores, with protected memory and isolated programs.
- **Storage:** NVMe, SATA and USB sticks.
- **Devices:** USB keyboard and mouse, sound, and wired network cards.
- **Network:** Internet connection with encrypted connections.
- **Interface:** Arabic and English desktop with right-to-left text.
- **Programs:** terminal, file manager with tabs and smart Arabic search, text editor, image viewer, calculator, system monitor, settings, app store and web browser.
- **Security:** a digital signature on every official release, and Hamza Guard to check and repair system files.
- **Tools:** screenshots, ZIP compression and extraction, and an automatic daily backup.

## 6. Project status

HamzaOS can be developed further, it is not finished yet, and I keep working on it. It has been tested on a real computer and in the QEMU emulator.
Coming next: the Wi-Fi driver, better sound support on more machines, and more file formats.

**Download:** https://github.com/HamzaOS-Official/HamzaOS/releases
**Website:** https://hamzajabbaros.github.io/

---
© 2026 Hamza Jabbar Hussein Al-Bajlan. All rights reserved.
