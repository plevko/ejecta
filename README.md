# Ejecta

Safe removal of external drives from the Windows tray. The menu opens instantly, and when a drive can't be ejected, it shows which program is using it.

## What it does

- **Instant menu.** Click the tray icon to see your external drives (USB sticks, external disks, card readers and cameras) with their letters, names and sizes. The list is kept up to date as drives come and go, so opening the menu never wakes a sleeping disk.
- **Shows what blocks an eject.** When Windows refuses an eject, the menu opens again and lists the programs using the drive, with **Close** for each one and **Close all**. Once they have closed, the drive ejects by itself.
- **Never interrupts a copy.** Ejecta never forces a drive out. While a program is still copying to or from the drive, the eject is refused and the copy carries on. **Close** works like the program's own close button, so the program can still ask to save or cancel.
- **Clears the usual blockers.** When the Windows thumbnail helper keeps a photo on the drive open, Ejecta ends it and ejects again.
- **Tells you when to unplug.** A Windows notification says when a drive can be unplugged.
- **Small.** One exe of about 120 KB, with nothing else to install.
- **Updates itself.** New versions install by themselves within a day, never during an eject. **Options > Automatic updates** in the menu turns that off.

## Download

Get the latest version from the [Releases page](https://github.com/plevko/ejecta/releases/latest):

- **Installer** (`Ejecta-1.0.5.msi`, about 320 KB): installs for your user without admin rights and starts Ejecta. Ejecta starts with Windows from then on; **Options > Start with Windows** in its menu turns that off.

**"Windows protected your PC":** Ejecta isn't signed with a paid code-signing certificate, so Windows SmartScreen warns about it at first. Click **More info**, then **Run anyway**. Each release lists the SHA-256 checksum of the installer and a VirusTotal scan, so you can check the file you downloaded.

**Requirements:** Windows 10 version 2004 or later, or Windows 11, on a 64-bit PC.

## Uninstall

**Windows Settings → Apps → Installed apps → Ejecta → Uninstall.**
