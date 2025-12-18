## Emulator Details

Version 1.19.3 [Github](https://github.com/hrydgard/ppsspp) 

ArkOS Details [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#playstation-portable-psp) 

The PPSSPP controls services has been disabled when using the default emulator, as the functions that are provided by the service are now included in the emulator.

***
## Controls
![](https://wiki.recalbox.com/tutorials/controllers/controllers/use-psp-as-controller/psp-config.png)

### Emulator Game Controls

| PSP         | G80CA-MB                     |
|-------------|------------------------------|
| Circle      | A Button (Right)             |
| Square      | B Button (Bottom)            |
| Triangle    | X Button (Top)               |
| Square      | Y Button (Left)              |
| Left        | L1 Button                    |
| Right       | R1 Button                    |
| D-Pad Up    | D-Pad Up                     |
| D-Pad Down  | D-Pad Down                   |
| D-Pad Left  | D-Pad Left                   |
| D-Pad Right | D-Pad Right                  |
| Select      | Select Button                |
| Start       | Start Button                 |
| Nub Up      | Left Analogue Up             |
| Nub Down    | Left Analogue Down           |
| Nub Left    | Left Analogue Left           |
| Nub Right   | Left Analogue Right          |

### Emulator Controls
| Action       | Combination                  |
|--------------|------------------------------|
| PPSSPP Menu  | L3 + R3                      | 
| Quit PSP     | Start + Select               | 
| Reset PSP    | L2 + R2                      | 
| Save State   | L2 + B Button                | 
| Load State   | L2 + A Button                |
| Prev State   | L2 + Y Button                | 
| Next State   | L2 + X Button                | 
| Fast Fwd     | R1 + D-Pad Right             |
| Rewind       | R1 + D-Pad Left              |

*** Files and configuration
## Directories

The ppsspp.ini and ppsspp.ini.sdl is installed in /roms/psp/ppsspp/PSP/SYSTEM after the first boot. The source used to be roms.tar, which was deleted after extraction of its files into /rom (EASYROMS). [AeolusUX](https://github.com/AeolusUX) has moved into /.rm_rom/psp/ppsspp/PSP/SYSTEM and they remain consistent after the /root/firstboot.sh has finished. There is a backup version of the files stored in /opt/ppsspp/backupofroms folder, but I have not had the time to find the tools script that restores them.

When emulationstation calls PPSSPPSDL via /use/local/bin/ppsspp.sh to start ppsspp.sh copies /roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini.sdl over /roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini as the ini file is shared with the GO version of PPSSPP. On exit ppsspp.sh copies  roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini back over /roms/psp/ppsspp/PSP/SYSTEM/ppsspp.ini.sdl

### control.ini
```[ControlMapping]
[ControlMapping]
Up = 10-19
Down = 10-20
Left = 10-21
Right = 10-22
Circle = 1-54,10-189
Cross = 1-52,10-190
Square = 1-47,10-188
Triangle = 1-29,10-191
Start = 1-62,10-197
Select = 1-66,10-196
L = 1-45,10-193
R = 1-51,10-192
An.Up = 10-4007
An.Down = 10-4006
An.Left = 10-4001
An.Right = 10-4000
Analog limiter = 1-60
RapidFire = 1-59
Unthrottle = 1-61
SpeedToggle = 1-68
Pause = 10-107:10-106
Save State = 10-4008:10-190
Load State = 10-4008:10-189
Previous Slot = 10-4008:10-188
Next Slot = 10-4008:10-191
Rewind = 10-4010:10-21
Fast-forward = 10-4010:10-22
Exit App = 10-197:10-196
Reset = 10-4008:10-4010

