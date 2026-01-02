## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Hatari |
| Core Name | [lr-hatari](https://docs.libretro.com/library/hatari/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#atari-st) |
| EASYROMS Folder | atarist |
| Linux Path | /roms/atarist |
| BIOS File | /bios/tos.img |

* Emulator does not support ZIP files, so unzip all the disk images into the atarist folder.

***

## Controls

![](https://www.neoteo.com/wp-content/uploads/2011/09/1200px-Atari_1040STf.jpg)

### Emulator Game Controls

| Atari ST | G80CA-MB |
|-|-|
| Joystick Turbo Fire | A Button (Right) |
| Joystick Fire / Mouse Button | B Button (Bottom) |
| Keyboard Return | X Button (Top) |
| Keyboard Space | Y Button (Left) |
| On Secreen Keyboard | Start Button |
| Toggle OSK Shift | L1 Button |
| Toggle OSK Page | R1 Button |
| Decrease Mouse Speed | L2 Button |
| increase Mouse Speed | R2 Button |
| Toggle Joy Mouse | L3 Button |
| Toggle Status | R3 Button |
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
| Hatari Menu | Select Button |
| Select | B Button (Bottom) |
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