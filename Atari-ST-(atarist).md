## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Hatari |
| Core Name | [lr-hatari](https://docs.libretro.com/library/hatari/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#atari-st) |
| EASYROMS Folder | atarist |
| Linux Path | /roms/atarist |
| BIOS File | /bios/tos.img |

* Emulator does not support IPF files.

***

## Controls

![](https://www.neoteo.com/wp-content/uploads/2011/09/1200px-Atari_1040STf.jpg)

* Most Atari ST games do not boot directly; instead, TOS will boot. Use L3 to go into mouse mode and open the floppy drive with B (mouse click). Double-click the .PRG File to commence.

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

### Hatari Internal Menu Controls
| Action | Key/Combination |
|-|-|
| Hatari Menu | Select Button |
| Mouse Button | B Button (Bottom) |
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

### Core Configuration 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
NA
```

### Core Configuration Directory Overides
/home/ark/.config/retroarch/config/Hatari/atarist.cfg

```
aspect_ratio_index = "22"
custom_viewport_height = "800"
video_ctx_scaling = "true"
video_vsync = "false"

```

### Core Options Directory Override
/home/ark/.config/retroarch32/config/Hatari/atarist.opt

```
hatari_autoload_config = "false"
hatari_autoloadb = "false"
hatari_emulated_mouse_speed = "2"
hatari_fastboot = "true"
hatari_fastfdc = "true"
hatari_forcerefresh = "2"
hatari_frameskips = "0"
hatari_joymousestatus_display = "1"
hatari_led_status_display = "true"
hatari_machinetype = "st"
hatari_mapper_a = "JOYSTICK_TURBOFIRE"
hatari_mapper_b = "JOYSTICK_FIRE"
hatari_mapper_down = "JOYSTICK_DOWN"
hatari_mapper_l = "TOGGLE_VKBS"
hatari_mapper_l2 = "MOUSE_SLOWER"
hatari_mapper_l3 = "TOGGLE_JOYMOUSE"
hatari_mapper_ld = "JOYSTICK_DOWN"
hatari_mapper_left = "JOYSTICK_LEFT"
hatari_mapper_ll = "JOYSTICK_LEFT"
hatari_mapper_lr = "JOYSTICK_RIGHT"
hatari_mapper_lu = "JOYSTICK_UP"
hatari_mapper_r = "TOGGLE_VKBP"
hatari_mapper_r2 = "MOUSE_FASTER"
hatari_mapper_r3 = "TOGGLE_STATUSBAR"
hatari_mapper_rd = "---"
hatari_mapper_right = "JOYSTICK_RIGHT"
hatari_mapper_rl = "---"
hatari_mapper_rr = "---"
hatari_mapper_ru = "---"
hatari_mapper_select = "TOGGLE_SETTINGS"
hatari_mapper_start = "TOGGLE_VKBD"
hatari_mapper_up = "JOYSTICK_UP"
hatari_mapper_x = "RETROK_RETURN"
hatari_mapper_y = "RETROK_SPACE"
hatari_mouse_control_stick = "0"
hatari_nokeys = "false"
hatari_nomouse = "false"
hatari_polarized_filter = "false"
hatari_ramsize = "1"
hatari_reset_type = "1"
hatari_start_in_mouse_mode = "false"
hatari_tosimage = "default"
hatari_twojoy = "true"
hatari_video_crop_overscan = "true"
hatari_writeprotect_floppy = "off"
```