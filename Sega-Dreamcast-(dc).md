## Emulator Details

| Emulator| [Retroarch32](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | lr-flycast |
| Core Version | lr-flycast |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#dreamcast) |
| EASYROMS Folder | dreamcast |
| Linux Path | /roms/dreamcast |
| BIOS File | /bios/dc/dc_boot.bin |
| BIOS File | /bios/dc/dc_flash.bin |

BIOS Files must be included for full-speed emulation.

***

## Controls

### Emulator Game Controls

| Dreamcast | G80CA-MB |
|-------------|------------------------------|
| Circle | A Button (Right) |
| Square | B Button (Bottom) |
| Triangle | X Button (Top) |
| Square | Y Button (Left) |
| Left Trigger | L1 Button |
| Right Trigger | R1 Button |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |
| Analog Up | Left Analogue Up |
| Analog Down | Left Analogue Down |
| Analog Left | Left Analogue Left |
| Analog Right | Left Analogue Right |

### Emulator Controls
| Action       | Combination                  |
|--------------|------------------------------|
| Retroarch Menu | L3 + R3                      | 
| Quit Retroarch | Start + Select               | 

*** 

## Retroarch onfiguration

### Flycast Core Overrides /home/ark/.config/retroarch32/config/Flycast/Flycast.cfg

```
audio_max_timing_skew = "0.050000"
input_overlay_opacity = "0.699998"
input_player1_analog_dpad_mode = "0"
menu_framebuffer_opacity = "0.899999"
menu_wallpaper_opacity = "0.300000"
state_slot = "0"
video_message_pos_x = "0.050000"
video_message_pos_y = "0.050000"
video_scale_integer = "true"
video_scale_integer_scaling = "2"
video_smooth = "true"

```


### Flycast Controller Remap /home/ark/.config/retroarch32/config/remaps/Flycast/Flycast.rmp
```
input_libretro_device_p1 = "1"
input_player1_analog_dpad_mode = "0"
input_player1_btn_l = "12"
input_player1_btn_l2 = "-1"
input_player1_btn_r = "13"
input_player1_btn_r2 = "-1"
input_remap_port_p1 = "0"
input_turbo_allow_dpad = "false"
input_turbo_bind = "-1"
input_turbo_button = "0"
input_turbo_duty_cycle = "0"
input_turbo_enable = "true"
input_turbo_mode = "1"
input_turbo_period = "6"
```


