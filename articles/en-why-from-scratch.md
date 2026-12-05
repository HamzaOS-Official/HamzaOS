# Why I am building an operating system from scratch

**By Hamza Jabbar Hussein Al-Bajlan**

Most new operating systems we hear about are built on the Linux kernel, with a new look and a new name.
HamzaOS started from the first page instead: the kernel, the boot loader, memory management, the disk, keyboard and mouse drivers,
the desktop and the file manager are all written by hand in C and Assembly.

## Why take the hard road?

**First: real understanding.** When you write the kernel yourself, you learn how a computer really works: how the CPU starts,
how memory is divided, and how a key press travels to the screen. Using a ready-made system does not teach that.

**Second: independence.** A system written from scratch does not inherit anyone else's limits or decisions. I can design it my way
and make Arabic a first-class language, not an add-on: right-to-left text, and an Arabic search that knows «أحمد» and «احمد» are the same word.

**Third: security from the ground up.** HamzaOS checks every system file at boot, and every official release carries a digital
signature named HamzaJabbarH101OS. If something is changed without permission, the system detects it and repairs it.

**Fourth: proof that it can be done from here.** I wanted to show that a project of this size can start in Iraq.

## Where is it today?

HamzaOS boots on a real computer, runs on all CPU cores, reads NVMe, SATA and USB storage,
and has a web browser, a file manager, a system monitor and automatic updates.

To be honest, the road is still long. The Wi-Fi driver is not finished, sound does not work on every machine,
and it may not boot on every computer the first time. Every release fixes new problems.

## Try it

The official release is free to download for personal use:
https://github.com/HamzaOS-Official/HamzaOS/releases

---
© 2026 Hamza Jabbar Hussein Al-Bajlan. All rights reserved.
