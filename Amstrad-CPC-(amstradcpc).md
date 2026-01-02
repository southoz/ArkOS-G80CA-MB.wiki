## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Crocods |
| Core Name | [lr-crocods](https://docs.libretro.com/library/crocods/)|
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#amstrad-cpc) |
| EASYROMS Folder | amstradcpc|
| Linux Path | /roms/amstradcpc |

* Emulator does not support ZIP files, so unzip all the disk images into the amstradcpc folder.

***

## Controls

![](https://2.bp.blogspot.com/-gnw22RcMCMI/VuG1BZQvXoI/AAAAAAAAGLY/_AbCI1bWBTI/s1600/Amstrad%2Bcpc%2B6128%2Bcompleto.jpg)

### Emulator Game Controls

| Amstrad CPC | G80CA-MB |
|-------------|------------------------------|
| Joystick Fire | A Button (Right) |
| Joystick Up | B Button (Bottom) |
| Keyboard Return | X Button (Top) |
| Keyboard Space | Y Button (Left) |
| On Secreen Keyboard | Start Button |
| Keyboard 1 | L1 Button |
| Keyboard 2 | R2 Button |
| Keyboard 3 | L3 Button |
| Keyboard 4 | R2 Button |
| Joystick Up | D-Pad Up |
| Joystick Down | D-Pad Down |
| Joystick Left | D-Pad Left |
| Joystick Right | D-Pad Right |
| Joystick Up | Left Analogue Up |
| Joystick Down | Left Analogue Down |
| Joystick Left | Left Analogue Left |
| Joystick Right | Left Analogue Right |

### Crocodc Internal Menu Controls
| Action | Key/Combination |
|-|-|
| Crocods Menu | Select Button |
| Select | A Button (Right) |
| Back | B Button (Bottom) |
| Up | D-Pad Up |
| Down | D-Pad Down |
| Left | D-Pad Left |
| Right | D-Pad Right |

### Emulator Controls
| Action | Key/Combination |
|-|-|
| Retroarch Menu | Function | 
| Quit Retroarch | Start + Select | 
| Save State | Select+ B Button | 
| Load State | Select + A Button |
| Prev State | Select + Y Button | 
| Next State | Select + X Button | 
| Fast Fwd | Select + D-Pad Right |
| Rewind | Select + D-Pad Left | 

*** 

## Retroarch Core options

* Crocods uses a separate configuration file 

### Core Configuration 
/home/ark/.crocdos/crocdos.ini

```
[display]
color                          = 1
resize                         = 2
scanline                       = 0


[sound]
enabled                        = 1


[joy]
up                             = 72
down                           = 73
left                           = 74
right                          = 75
start                          = 80
a                              = 76
b                              = 77
x                              = 18
y                              = 47
l                              = 64
r                              = 65
l2                             = 57
r2                             = 56


[menu]
up                             = empty
down                           = empty
left                           = empty
right                          = empty
start                          = virtualkeyboard
a                              = empty
b                              = empty
x                              = empty
y                              = empty
l                              = empty
r                              = empty
l2                             = empty
r2                             = empty


[key]
emulation                      = 3

[path]
file                           = /roms/amstradcpc

```