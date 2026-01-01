## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | blueMSX |
| Core Name | [lr-bluemsx](https://docs.libretro.com/library/bluemsx/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#msx) |
| EASYROMS Folder | msx |
| Linux Path | /roms/msx |
| BIOS File | See Note Below  |

### BIOS Information

The MSX BIOS require the installation of the Machines and Databases folders into the bios folder, see [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#msx) for details

***

## Controls

![](https://cdn.mos.cms.futurecdn.net/TGWtagjALLaF6YNC9BMzgT.jpg)

### Emulator Game Controls

| MSX | G80CA-MB |
|-------------|------------------------------|
| Button 2 | A Button (Right) |
| Button 1 | B Button (Bottom) |
| Button 4 | X Button (Top) |
| Button 3 | Y Button (Left) |
| Button 5 | L1 Button |
| Button 6 | R1 Button |
| Joystick Up | D-Pad Up |
| Joystick Down | D-Pad Down |
| Joystick Left | D-Pad Left |
| Joystick Right | D-Pad Right |
| Joystick Up | Left Analogue Up |
| Joystick Down | Left Analogue Down |
| Joystick Left | Left Analogue Left |
| Joystick Right | Left Analogue Right |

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

## blueMSX Core options

### blueMSX Core Options 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
bluemsx_auto_rewind_cas = "ON"
bluemsx_cartmapper = "Auto"
bluemsx_msxtype = "Auto"
bluemsx_nospritelimits = "OFF"
bluemsx_overscan = "disabled"
bluemsx_sound_io_enable = "disabled"
bluemsx_vdp_synctype = "Auto"
bluemsx_ym2413_enable = "enabled"
```

### Directory Contents Core Options Overide
/home/ark/.config/retroarch32/config/remaps/TBA

```
TBA
```

### Directory Contents Controller Remap 
/home/ark/.config/retroarch32/config/remaps/TBA

```
TBA
```


