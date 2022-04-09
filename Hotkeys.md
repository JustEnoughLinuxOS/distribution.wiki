# RetroArch Hotkeys
* [Hotkey Enable](https://docs.libretro.com/guides/input-and-controls/#hotkey-controls): Select (Hold)
  * Exit: Start (Press Twice)
  * Menu: X
  * Show/Hide FPS: Y
  * Save State: R1
  * Load State: L1
  * Rewind: L2
  * Fast-Forward Toggle: R2

# Emulator Hotkeys and Button Assignments
<table>
  <tr style="vertical-align:top">
    <th align="left">Emulator</th><th align="left">Notes</th>
  </tr>
  <tr>
    <td><a href="https://github.com/midwan/amiberry/wiki">Amiberry</a></td><td><a href="https://github.com/midwan/amiberry/wiki/Kickstart-ROMs-(BIOS)">Standalone</a></td>
  </tr>
  <tr>
    <td><a href="http://maniacsvault.net/ecwolf/wiki/Main_Page">ecwolf</a></td><td><a href="http://maniacsvault.net/ecwolf/wiki/Game_data">Game Engine</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/coelckers/gzdoom">gzdoom</a></td><td><a href="https://zdoom.org/wiki/IWAD">Game Engine</a></td>
  </tr>
  <tr>
    <td><a href="https://git.tuxfamily.org/hatari/hatari.git">Hatari (Hatarisa)</a></td><td><a href="https://docs.libretro.com/library/hatari/#bios">Standalone</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/DirtBagXon/hypseus-singe">Hypseus</a></td><td><a href="https://www.daphne-emu.com:9443/mediawiki/index.php/Main_Page">Standalone</a></td>
  </tr>
  <tr>
    <td><a href="https://github.com/drfrag666/gzdoom">lzdoom</a></td><td><a href="https://zdoom.org/wiki/IWAD">Game Engine</a></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/mupen64plus/mupen64plus-video-glide64mk2">mupen64plus (mupen64plussa)</a></td><td><a href="https://mupen64plus.org/docs">Standalone</a>
    
```
SELECT        hotkey enable
START         start
B             a
Y             b
RIGHT ANALOG  C-stick
LEFT ANALOG   analog
L1            L
L2            Z
R1            R

HOTKEYS
=======
SELECT+START  exit to EmulationStation ("ES")
SELECT+R1     save state
SELECT+L1     load state
SELECT+Y      screenshot
SELECT+B      reset current game
```
CONTROLLER PROFILES

Z and L button assignment can be changed in ES.

* Highlight the game and press X
* Select ADVANCED GAME OPTIONS (A to confirm)
* Set EMULATOR to either MUPEN64PLUSSA
* Change INPUT CONFIGURATION
  * DEFAULT:       L1 = L, L2 = Z
  * Z & L SWAP:    L1 = Z, L2 = L
  * CUSTOM:        Users can create their own controller layout in ```/storage/.configs/game/configs/mupen64plussa```
</td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/DCurrent/openbor">Openbor</a></td><td><a href="https://www.chronocrash.com/forum/index.php?resources/">Standalone</a>
    
```
START         start, confirm
A             attack 1
X             attack 2
L1            attack 3
R1            attack 4
B             jump
Y             special
D-PAD         up/down/left/right
SELECT        cancel, screenshot
```
note: pressing A on title screen will exit

</td>
  </tr>
  <tr>
    <td valign="top"><a href="https://github.com/hrydgard/ppsspp">PPSSPPSDL</a></td><td><a href="https://www.ppsspp.org/faq.html">Standalone</a>

```
START         start
SELECT        select
B             cross
A             circle
X             triangle
Y             square
L1            L
R1            R
ANALOG LEFT   analog
ANALOG RIGHT  cross(down) circle(right) triangle(up) square(left)
D-PAD         up/down/left/right
R3            PPSSPPSDL menu
```
</td>
  </tr>
  <tr>
    <td><a href="https://zdoom.org/wiki/Raze">Raze</a></td><td><a href="https://zdoom.org/wiki/Raze#Supported_games">Game Engine</a></td>
  </tr>
  <tr>
    <td><a href="https://www.scummvm.org">Scummmvm (Scummvmsa)</a></td><td><a href="https://www.scummvm.org/compatibility/">Standalone</a></td>
  </tr>
  <tr>
    <td valign="top"><a href="https://vice-emu.sourceforge.io/vice_toc.html">vice (vicesa)</a></td><td><a href="https://vice-emu.sourceforge.io/vice_2.html#SEC5">Standalone</a>

```
SELECT        onscreen keyboard
START         show menu
A             back (in menus); show menu
B             fire (joystick port 1); confirm (in menus)
L1            back (in menus); show menu
L2            assign hotkey
L3            fire (joystick port 2)
R1            confirm (in menus)
R2            swap joystick port (either [left analog + B=fire] or [right analog + L3=fire])
```
Notes: 

Games will require keyboard key presses to progress through messages and to launch 
(e.g. SPACE, RSTR [run/start], F3, F7). 

SELECT to show onscreen keyboard, left analog/d-pad to move cursor, B to confirm 

C= on keyboard resets the machine

L2 to assign highlighted key or menu function to gamepad button (save config to retain)

To cancel onscreen keyboard, move cursor to blank area and A/L1 to close keyboard
or click on X in top left corner of keyboard

Joystick can be assigned to port 1 or 2. R2 to switch ports.
port 1: [left analog] + [B = fire]
port 2: [right analog] + [L3 = fire].

To quit emulator, START, highlight Exit Emulator, B to confirm
</td>
  </tr>
  <tr>
    <td valign="top"><a href="http://wiki.yabause.org/index.php5?title=Documentations">Yabasanshiro</a></td><td><a href="http://www.uoyabause.org">Standalone</a>
    
```
SELECT        menu
START         start
D-PAD         up/down/left/right
Y             a
B             b
A             c
X             x
L1 (shoulder) y
R1 (shoulder) z
L2 (trigger)  l
R2 (trigger)  r
LEFT ANALOG   analog stick
```
</td>
  </tr>
  <tr>
    <td valign="top"><a href="https://www.retroarch.com">Retroarch with Libretro Cores (<strong>RA:</strong>)</a></td><td>64-bit and 32-bit versions use shared config files
    
```
SELECT+START: exit (press twice)
SELECT+A:     pause emulation
SELECT+B:     reset emulation
SELECT+X:     Retroarch menu
SELECT+Y:     toggle fps
SELECT+L1:    load state
SELECT+R1:    save state
SELECT+L2:    rewind toggle
SELECT+R2:    fast-forward toggle
```
  </td>
  </tr>
  <tr>
    <td><a href="https://github.com/christianhaitian/PortMaster/blob/main/README.md">Port Master</a></td><td><a href="https://github.com/christianhaitian/PortMaster/wiki">Port Installer</a></td>
  </tr>
</table>

# Button Codes
<table>
  <tr style="vertical-align:top">
    <th align="left">Joypad Button</th><th align="left"><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L63">RG552</a></th><th align="left"><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L33">RG351MP</a></th><th align="left"><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351P/M</a></th><th align="left"><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351V</a></th>
  </tr>
  <tr>
  <td>
<strong>DIGITAL</strong></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L63">RG552</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L33">RG351MP</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351P/M</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351V</a></td></tr>
  <tr><td>
A (EAST)      </td><td>1  (305)</td><td>1  (305)</td><td>0  (305)</td><td>0  (305)</td></tr>
  <tr><td>
B (SOUTH)     </td><td>0  (304)</td><td>0  (304)</td><td>1  (304)</td><td>1  (304)</td></tr>
  <tr><td>
X (NORTH)     </td><td>2  (307)</td><td>2  (307)</td><td>2  (307)</td><td>2  (307)</td></tr>
  <tr><td>
Y (WEST)      </td><td>3  (308)</td><td>3  (308)</td><td>3  (308)</td><td>3  (306)</td></tr>
  <tr><td>
L1     </td><td>4  (310)</td><td>4  (310)</td><td>4  (310)</td><td>4  (310)</td></tr>
  <tr><td>
L2     </td><td>6  (312)</td><td>6  (312)</td><td>10 (312)</td><td>10 (312)</td></tr>
  <tr><td>
L3     </td><td>11 (317)</td><td>14 (706)</td><td>8  (317)</td><td>8  (317)</td></tr>
  <tr><td>
R1     </td><td>5  (311)</td><td>5  (311)</td><td>5  (311)</td><td>5  (311)</td></tr>
  <tr><td>
R2     </td><td>7  (313)</td><td>7  (313)</td><td>11 (313)</td><td>11 (313)</td></tr>
  <tr><td>
R3     </td><td>12 (318)</td><td>15 (707)</td><td>9  (318)</td><td>9  (318) Fn</td></tr>
  <tr><td>
SELECT </td><td>8  (314)</td><td>12 (704)</td><td>7  (314)</td><td>7  (314)</td></tr>
  <tr><td>
START  </td><td>9  (315)</td><td>13 (705)</td><td>6  (315)</td><td>6  (315)</td></tr>
  <tr><td>
HOTKEY ENABLE   </td><td>10 (316)     </td><td>12 (704)     </td><td>7  (314)     </td><td>7  (314)     </td></tr>
  <tr><td>
DPAD UP         </td><td>13 (544)     </td><td>8  (544)     </td><td>hat(1) (16 -ve)</td><td>hat(1) (16 -ve)</td></tr>
  <tr><td>
DPAD DOWN       </td><td>14 (545)     </td><td>9  (545)     </td><td>hat(4) (16 +ve)</td><td>hat(4) (16 +ve)</td></tr>
  <tr><td>
DPAD LEFT       </td><td>15 (546)     </td><td>10 (546)     </td><td>hat(8) (17 -ve)</td><td>hat(8) (17 -ve)</td></tr>
  <tr><td>
DPAD RIGHT      </td><td>16 (547)     </td><td>11 (547)     </td><td>hat(2) (17 +ve)</td><td>hat(2) (17 +ve)</td></tr>
  <tr><td>
<strong>ANALOG</strong></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L63">RG552</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L33">RG351MP</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351P/M</a></td><td><a href="https://github.com/JustEnoughLinuxOS/distribution/blob/5ae14a65cc446c1e6f7083ac47adeafc806134a6/packages/ui/emulationstation/config/es_input.cfg#L6">RG351V</a></td></tr>
  <tr><td>
LEFTANALOGLEFT   </td><td>AXIS 0 -ve</td><td>AXIS 0 -ve</td><td>AXIS 0 +ve</td><td>AXIS 0 +ve</td></tr>
  <tr><td>
LEFTANALOGRIGHT  </td><td>AXIS 0 +ve</td><td>AXIS 0 +ve</td><td>AXIS 0 -ve</td><td>AXIS 0 -ve</td></tr>
  <tr><td>
LEFTANALOGUP     </td><td>AXIS 1 -ve</td><td>AXIS 1 -ve</td><td>AXIS 1 +ve</td><td>AXIS 1 +ve</td></tr>
  <tr><td>
LEFTANALOGDOWN   </td><td>AXIS 1 +ve</td><td>AXIS 1 +ve</td><td>AXIS 1 -ve</td><td>AXIS 1 -ve</td></tr>
  <tr><td>
RIGHTANALOGLEFT  </td><td>AXIS 2 -ve</td><td>AXIS 2 -ve</td><td>AXIS 2 -ve</td><td></td></tr>
  <tr><td>
RIGHTANALOGRIGHT </td><td>AXIS 2 +ve</td><td>AXIS 2 +ve</td><td>AXIS 2 +ve</td><td></td></tr>
  <tr><td>
RIGHTANALOGUP    </td><td>AXIS 3 -ve</td><td>AXIS 3 -ve</td><td>AXIS 3 -ve</td><td></td></tr>
  <tr><td>
RIGHTANALOGDOWN  </td><td>AXIS 3 +ve</td><td>AXIS 3 +ve</td><td>AXIS 3 +ve</td><td></td>
  </tr>
</table>
