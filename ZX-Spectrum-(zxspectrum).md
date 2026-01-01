## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Fuse |
| Core Name | [lr-fuse](https://docs.libretro.com/library/fuse/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#zx-spectrum) |
| EASYROMS Folder | zxspectrum |
| Linux Path | /roms/zxspectrum |

* Emulator has been configured as Spectrum 128K 

***

## Controls

![](https://sinclair.comboios.info/sinclair/sinclair_zx-spectrum3.jpg)

### Emulator Game Controls

* The ZX Spectrum has been configured with a Kempston Joystick. The OSK (Start Button) is used to navigate most games' start menus and select the joystick type. The following includes standard keys for the game's start menu navigation.


| ZX Spectrum | G80CA-MB |
|-------------|------------------------------|
| Joystick Fire | A Button (Right) |
| Joystick Up | B Button (Bottom) |
| Keyboard Return | X Button (Top) |
| Keyboard Space | Y Button (Left) |
| On Secreen Keyboard | Start Button |
| Keyboard j (Joystick) | L2 Button |
| Keyboard q (Quit)| R2 Button |
| Keyboard 1 (Player 1) | L3 Button |
| Keyboard 2 (Player 2) | R2 Button |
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

## Retroarch Core options

### Core Configuration 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
fuse_ay_stereo_separation = "none"
fuse_fast_load = "enabled"
fuse_hide_border = "disabled"
fuse_joypad_a = "<none>"
fuse_joypad_b = "<none>"
fuse_joypad_down = "<none>"
fuse_joypad_l = "<none>"
fuse_joypad_l2 = "<none>"
fuse_joypad_l3 = "<none>"
fuse_joypad_left = "<none>"
fuse_joypad_r = "<none>"
fuse_joypad_r2 = "<none>"
fuse_joypad_r3 = "<none>"
fuse_joypad_right = "<none>"
fuse_joypad_start = "<none>"
fuse_joypad_up = "<none>"
fuse_joypad_x = "<none>"
fuse_joypad_y = "<none>"
fuse_key_hold_time = "500"
fuse_key_ovrlay_transp = "enabled"
fuse_load_sound = "enabled"
fuse_machine = "Spectrum 48K"
fuse_speaker_type = "tv speaker"
```

### Core Configuration Directory Overides
/home/ark/.config/retroarch/config/Fuse/zxspectrum.cfg

```
aspect_ratio_index = "22"
```

### Core Options Directory Override
/home/ark/.config/retroarch32/config/Fuse/zxspectrum.opt

```
fuse_auto_load = "enabled"
fuse_auto_size_savestate = "enabled"
fuse_ay_stereo_separation = "none"
fuse_display_joystick_type = "enabled"
fuse_emulation_speed = "100"
fuse_fast_load = "enabled"
fuse_joypad_a = "<none>"
fuse_joypad_b = "<none>"
fuse_joypad_down = "<none>"
fuse_joypad_l = "<none>"
fuse_joypad_l2 = "j"
fuse_joypad_l3 = "1"
fuse_joypad_left = "<none>"
fuse_joypad_r = "<none>"
fuse_joypad_r2 = "q"
fuse_joypad_r3 = "2"
fuse_joypad_right = "<none>"
fuse_joypad_start = "<none>"
fuse_joypad_up = "<none>"
fuse_joypad_x = "<none>"
fuse_joypad_y = "<none>"
fuse_key_hold_time = "500"
fuse_key_ovrlay_transp = "enabled"
fuse_load_sound = "enabled"
fuse_machine = "Spectrum 128K"
fuse_size_border = "full"
fuse_speaker_type = "tv speaker"
```

### Directory Contents Controller Remap 
/home/ark/.config/retroarch/config/remaps/Fuse/zxspectrum.rmp

```
input_libretro_device_p1 = "513"
input_player1_analog_dpad_mode = "1"
input_player1_btn_l = "-1"
input_player1_btn_r = "-1"
input_player1_btn_select = "-1"
input_player1_btn_start = "2"
input_player1_btn_x = "10"
input_player1_btn_y = "11"
input_remap_port_p1 = "0"
input_turbo_allow_dpad = "false"
input_turbo_bind = "-1"
input_turbo_button = "0"
input_turbo_duty_cycle = "0"
input_turbo_enable = "true"
input_turbo_mode = "1"
input_turbo_period = "6"
```


