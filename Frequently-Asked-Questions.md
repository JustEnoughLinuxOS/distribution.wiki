## Does JELOS offer any formal support?
  * No. JELOS is something that we develop for fun, it is provided as-is.  There are a variety of avenues to seek community help, but this is a tinkerer's distribution so you may need to get your hands dirty to solve your problems.
## Do you plan to add additional ports, software, or emulators?
  * I add things to JELOS as I have an itch to scratch, as does the community of contributors.  If you would like to add something to JELOS, pull requests are welcomed.
## Which emulators and game engines are supported by JELOS?
  * [See JELOS emulators and game engines](https://github.com/JustEnoughLinuxOS/distribution/wiki/JELOS-emulators-and-game-engines)
## Will you support my device?
  * If you send me a device and source code, I'll consider it.
## What if you stop working on JELOS?
  * I don't expect that to happen, however JELOS is an Open Source project hosted here on GitHub which means the source code is readily available for anyone in the world to pick up and continue where we left off.  Our [license model](https://tldrlegal.com/license/apache-license-2.0-(apache-2.0)) allows for this to happen by providing and encouraging redistribution ([freedom 2](https://www.gnu.org/philosophy/free-sw.en.html#four-freedoms)) and the right to distribute a modified version ([freedom 3](https://www.gnu.org/philosophy/free-sw.en.html#four-freedoms)).  JELOS only prohibits commercial use through our branding which is licensed by the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://tldrlegal.com/license/creative-commons-attribution-noncommercial-sharealike-4.0-international-(cc-by-nc-sa-4.0)).
## How can I disable root password rotation?
  * Password rotation can be disabled in the System Settings menu.  Once committed the root password may be edited in the same menu.
  * To set the root password over ssh and keep it in sync with EmulationStation, use ```setrootpass mynewpassword```.
  * Alternatively, copy your ssh key with ssh-copy-id, and leave rotation enabled.
    * ```ssh-copy-id root@jelos```
## I have an RG351P or I'm using a single microsd and I can't see the games partition in Windows or macOS.
  * JELOS does not create an ExFAT partition on SD1, and expands the full card using ext4.  You can copy files back and forth to this device using SAMBA over a network, or by loading your files onto a EXT4, ExFAT, or FAT32 formatted usb stick and copy them with 351FILES or over ssh.
    * Windows Users can connect to their device by unc path using the device name such as ```\\RG351P``` or by IP ```\\device IP address``` into the address bar in Windows Explorer.
    * Mac users can connect by selecting "Go" from the Finder menu, followed by "Connect to Server", then enter ```smb://RG351P``` or ```smb://device IP address```.
  * Log in as root.  The root password is required for access which can be found in the system menu.
## How do I do a manual update without connecting to a network?
Manually updating is simple.  If you have two microsd cards, copy the update file to the update folder on your second card using your Windows/Mac/Linux PC.  For users that only have a single card installation you will need a USB drive.  Follow the process below to complete an on-device offline update.
```
1. Insert a USB stick formatted with ExFAT, FAT32, or ExFAT into your PC.
2. Copy the JELOS update package (.tar) from our downloads page to the USB stick.
3. Insert the USB stick into your device.
4. Open 351Files from the tools menu.
5. Browse to /var/media/{YourUsbStick}.
6. Highlight the update package, press Y then select Copy.
7. Browse to /storage/roms/update.
8. Press Y then select Paste.
9. When complete press Y and select Quit.
10. Shut down the device using the start menu.
11. Remove the USB stick.
12. Power on the device.
```
## I want to add games to SD Card 1 and see them in my EmulationStation games list.
  * A custom facility has been added to JELOS to enable things such as this, to use it add a script to /storage/.config/autostart to create a bind mount and add your games to the directory on your primary SD card.  They will appear in ES after a restart of the ES service or a reboot.  To create a bind mount, use the example below, changing as necessary.
    * This example uses file name 001-bind.
    * If /storage/.config/autostart does not exist, make it with mkdir. ```mkdir /storage/.config/autostart```
    * ```#!/bin/bash```
    * ```mkdir -p /storage/roms/c64 /storage/c64 2>&1 >/dev/null```
    * ```mount --bind /storage/roms/c64 /storage/c64```
    * Make it executable with chmod. ```chmod 0755 /storage/.config/autostart/001-bind```

## How do I edit ```es_systems.cfg``` (for example, to modify the list of systems in EmuStation, add a custom core or script, or change the order that systems are displayed)?

  * Copy the custom version of ```es_systems.cfg``` to ```~/.config/emulationstation```
  * Stop emustation

`systemctl stop emustation`
  * Restart emustation to use the custom version

`systemctl restart emustation`

> Note: once it's edited any changes made by system updates will be ignored

## Where do I put bios files and files and Retroarch system files

  * They go in ```roms/bios```
  * System bios checker in ```game settings, missing bios``` identities missing files per emulator and indicates their required location

## Where do I put music files to enable background music within emulationstation (while browsing my game library)?
`/storage/roms/BGM`

## What is the difference between the governor performance settings?
[Interactive mode](https://patchwork.kernel.org/project/linux-pm/patch/1445967059-6897-1-git-send-email-czoborbalint@gmail.com/) ramps up faster than `ondemand`

Performance mode may help to resolve game stuttering issues  

## My game has slowdown and stuttering issues. What can I do to improve performance?
Try adjusting settings within the emulator, either retroarch core or standalone emulator configuration menu. Search online to check for recommended settings that others may have determined.

Try adjusting [governor performance settings](https://github.com/JustEnoughLinuxOS/distribution/wiki/Frequently-Asked-Questions#what-is-the-difference-between-the-governor-performance-settings)

## Where are log files stored?
`/var/log/`

Various logs are generated, including 
  * EmuStation logs `es_log.txt` (cumulative log of all ES activity), `es_launch_stdout.log` (last emulator launched from ES) and `es_launch_stderr.log` (blank if there wasn't an error for the last emulator launch)
  * Execution log `exec.log` (generic execution log that indicates what was last executed, including the command to launch the emulator) e.g. for gzdoom launch of heretic.doom `runemu.sh: Executing /usr/bin/bash start_gzdoom.sh /storage/roms/doom/heretic.doom`
  * Emulator-specific log (for non-retroarch emulators) e.g. `gzdoom.log` is the log specific to gzdoom to indicate whether there is any issue within the emulator when launching heretic.doom, noted above
  * Retroarch logs are [turned off by default](https://github.com/JustEnoughLinuxOS/distribution/blob/main/packages/games/emulators/retroarch/sources/RG503/retroarch.cfg#L420), but can be enabled within Retroarch (`Tools > Retroarch`: `Settings > Logging > Log to a File`), are stored in `/var/log/retroarch` and are quite detailed, so should provide sufficient detail to identify missing roms within a game's romset, configuration issues and other errors that prevent games from working

> Note: Retroarch uses a shared config file, so logging can be enabled within 64bit or 32bit and it will be enabled for all Retroarch cores