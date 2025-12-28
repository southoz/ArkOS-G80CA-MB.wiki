## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Beetle PCE Fast |
| Core Name | mednafen_pce_fast |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#pc-engineturbographx-16) |
| EASYROMS Folder | pcenginecd |
| Linux Path | /roms/pcenginecd |
| BIOS File | /bios/syscard3.pce |

***

## Controls

![](https://www.frontlinejp.net/wp-content/uploads/2020/04/controller-front-1536x1152.jpg)

### Emulator Game Controls

| Turbografx 16 CD | G80CA-MB |
|-|-|
| III Button | Y Button (Left) |
| I Button | B Button (Bottom) |
| II Button | A Button (Right) |
| IV Button | X Button (Top) |
| V Button | L1 |
| VI Button | R1 |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Run | Start Button |
| Select | Selects Button |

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

### Beetle PCE Fast Core Options 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
pce_fast_adpcmvolume = "100"
pce_fast_cdbios = "System Card 3"
pce_fast_cddavolume = "100"
pce_fast_cdimagecache = "disabled"
pce_fast_cdpsgvolume = "100"
pce_fast_cdspeed = "1"
pce_fast_default_joypad_type_p1 = "2 Buttons"
pce_fast_default_joypad_type_p2 = "2 Buttons"
pce_fast_default_joypad_type_p3 = "2 Buttons"
pce_fast_default_joypad_type_p4 = "2 Buttons"
pce_fast_default_joypad_type_p5 = "2 Buttons"
pce_fast_disable_softreset = "disabled"
pce_fast_frameskip = "disabled"
pce_fast_frameskip_threshold = "33"
pce_fast_hoverscan = "352"
pce_fast_initial_scanline = "3"
pce_fast_last_scanline = "242"
pce_fast_mouse_sensitivity = "1.25"
pce_fast_nospritelimit = "disabled"
pce_fast_ocmultiplier = "1"
pce_fast_palette = "RGB"
pce_fast_sound_channel_0_volume = "100"
pce_fast_sound_channel_1_volume = "100"
pce_fast_sound_channel_2_volume = "100"
pce_fast_sound_channel_3_volume = "100"
pce_fast_sound_channel_4_volume = "100"
pce_fast_sound_channel_5_volume = "100"
pce_fast_turbo_delay = "3"
pce_fast_turbo_toggle_hotkey = "disabled"
pce_fast_turbo_toggling = "disabled"
```

### Beetle PCE Fast Controller Remap 
/home/ark/.config/retroarch32/config/remaps/Flycast/dreamcast.rmp

```
input_libretro_device_p1 = "1"
input_player1_analog_dpad_mode = "1"
input_player1_btn_a = "0"
input_player1_btn_b = "8"
input_player1_btn_l = "11"
input_player1_btn_r = "10"
input_player1_btn_x = "1"
input_player1_btn_y = "9"
input_remap_port_p1 = "0"
input_turbo_allow_dpad = "false"
input_turbo_bind = "-1"
input_turbo_button = "0"
input_turbo_duty_cycle = "0"
input_turbo_enable = "true"
input_turbo_mode = "1"
input_turbo_period = "6"
```