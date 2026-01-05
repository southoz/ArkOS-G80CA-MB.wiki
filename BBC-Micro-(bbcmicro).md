## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | b2 |
| Core Name | [lr-b2](https://github.com/zoltanvb/b2-libretro) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#bbc-micro) |
| EASYROMS Folder | bbcmicro |
| Linux Path | bbcmicro |

- Emulator configured as a BBC Micro Model B+ 128K
- The emulator will start a game by extracting the text in the last bracket by executing CHAIN"(Text)" when R1 is pushed.

***

## Controls

<p align="center">
<img width="768" height="548" alt="image" src="https://github.com/user-attachments/assets/3640062a-f877-4782-82cd-dfd2db902650" />
</p>

### Emulator Game Controls

| BBC Micro | G80CA-MB |
|-------------|------------------------------|
| Joystick Fire | A Button (Right) |
| Keyboard Space | B Button (Bottom) |
| Keyboard Return | X Button (Top) |
| Keyboard Escape | Y Button (Left) |
| Keyboard 1 | L1 Button |
| Keyboard 2 | R1 Button |
| Keyboard n | L2 Button |
| Keyboard y | r2 Button |
| Keyboard Up Arrow | D-Pad Up |
| Keyboard Down Arrow | D-Pad Down |
| Keyboard Left Arrow | D-Pad Left |
| Keyboard Right Arrow | D-Pad Right |
| TBA | Start Button |
| TBA| Select Button |
| Joystick Up | Left Analogue Up |
| Joystick Down | Left Analogue Down |
| Joystick Left | Left Analogue Left |
| Joystick Right | Left Analogue Right |
| Mouse Up | Right Analogue Up |
| Mouse Down | Right Analogue Down |
| Mouse Left | Right Analogue Left |
| Mouse Right | Right Analogue Right |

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

### Retroarch Core options

### Core Configuration 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
NA
```

### Core Configuration Directory Overides
/home/ark/.config/retroarch/config/b2/bbcmicro.cfg

```
aspect_ratio_index = "22"
video_ctx_scaling = "true"
```

### Core Options Directory Override
/home/ark/.config/retroarch32/config/b2/bbcmicro.cfg

```
b2_autoboot = "true"
b2_joypad_A = "None"
b2_joypad_B = "Space"
b2_joypad_Down = "Cursor down"
b2_joypad_L = "1"
b2_joypad_L2 = "n"
b2_joypad_L3 = "j"
b2_joypad_Left = "Cursor left"
b2_joypad_R = "2"
b2_joypad_R2 = "y"
b2_joypad_R3 = "Break"
b2_joypad_Right = "Cursor right"
b2_joypad_Select = "None"
b2_joypad_Start = "None"
b2_joypad_Up = "Cursor up"
b2_joypad_X = "Return"
b2_joypad_Y = "Escape"
b2_model = "B+128"
```


