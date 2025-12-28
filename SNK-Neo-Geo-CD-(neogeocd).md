## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Neo CD |
| Core Name | [lr-neocd](https://github.com/libretro/neocd_libretro#readme) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#neo-geo-cd) |
| EASYROMS Folder | neogeocd |
| Linux Path | /roms/neogeocd |
| BIOS File | /bios/neocd/000-lo.lo |
| BIOS File | /bios/neocd/neocd.bin |
| BIOS File | /bios/neocd/neocd.srm |
***

## Controls

![](https://cdn.shopify.com/s/files/1/2280/4837/products/Neo-Geo-AES-Controller-FL_2048x2048.jpg?v=1650693530)

### Emulator Game Controls

| Neo Geo CD | G80CA-MB |
|-|-|
| Pad A | B Button (Bottom) |
| Pad B | A Button (Right) |
| Pad D | X Button (Top) |
| Pad C | Y Button (Left) |
| Joystick Up | Left Analogue Up |
| Joystick Down | Left Analogue Down |
| Joystick Left | Left Analogue Left |
| Joystick Right | Left Analogue Right |
| Start | Start Button |
| Select | Select Button |
| Pad CD | L1 |
| Pad AB | L1 |
| Pad BCD | L2 |
| Pad ABC | R2 |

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

### Neo Geo Core Options 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
fbneo-allow-depth-32 = "enabled"
fbneo-analog-speed = "100%"
fbneo-cpu-speed-adjust = "100%"
fbneo-diagnostic-input = "Hold Start"
fbneo-dipswitch-2020bb-Autofire = "Off"
fbneo-dipswitch-2020bb-BIOS = "MVS Asia/Europe ver. 6 (1 slot)"
fbneo-dipswitch-2020bb-Coin_chutes = "1"
fbneo-dipswitch-2020bb-Coin_chutes_2 = "2"
fbneo-dipswitch-2020bb-Commmunicaton = "Disabled"
fbneo-dipswitch-2020bb-Free_play = "Off"
fbneo-dipswitch-2020bb-Memory_card = "Writable"
fbneo-dipswitch-2020bb-New_card_type = "Normal"
fbneo-dipswitch-2020bb-Setting_mode = "Off"
fbneo-dipswitch-2020bb-Stop_mode = "Off"
fbneo-dipswitch-altbeast-Coin_A = "1 Coin  1 Credit"
fbneo-dipswitch-altbeast-Coin_B = "1 Coin  1 Credit"
fbneo-dipswitch-altbeast-Credits_needed = "1 to start, 1 to continue"
fbneo-dipswitch-altbeast-Demo_Sounds = "On"
fbneo-dipswitch-altbeast-Difficulty = "Normal"
fbneo-dipswitch-altbeast-Energy_Meter = "3"
fbneo-dipswitch-altbeast-Lives = "3"
fbneo-dipswitch-bstars2-Autofire = "Off"
fbneo-dipswitch-bstars2-BIOS = "MVS Asia/Europe ver. 6 (1 slot)"
fbneo-dipswitch-bstars2-Coin_chutes = "1"
fbneo-dipswitch-bstars2-Coin_chutes_2 = "2"
fbneo-dipswitch-bstars2-Commmunicaton = "Disabled"
fbneo-dipswitch-bstars2-Free_play = "Off"
fbneo-dipswitch-bstars2-Memory_card = "Writable"
fbneo-dipswitch-bstars2-New_card_type = "Normal"
fbneo-dipswitch-bstars2-Setting_mode = "Off"
fbneo-dipswitch-bstars2-Stop_mode = "Off"
fbneo-fm-interpolation = "4-point 3rd order"
fbneo-frameskip = "0"
fbneo-hiscores = "enabled"
fbneo-load-subsystem-from-parent = "enabled"
fbneo-neogeo-mode = "DIPSWITCH"
fbneo-sample-interpolation = "4-point 3rd order"
fbneo-samplerate = "48000"
fbneo-vertical-mode = "disabled"
```

### Neo Geo CD Controller Remap 
/home/ark/.config/retroarch32/config/remaps/NeoCD/neogeocd.rmp

```
input_libretro_device_p1 = "1"
input_player1_analog_dpad_mode = "1"
input_player1_btn_l = "14"
input_player1_btn_l2 = "15"
input_player1_btn_l3 = "-1"
input_player1_btn_r = "12"
input_player1_btn_r3 = "-1"
input_remap_port_p1 = "0"
input_turbo_allow_dpad = "false"
input_turbo_bind = "-1"
input_turbo_button = "0"
input_turbo_duty_cycle = "0"
input_turbo_enable = "true"
input_turbo_mode = "1"
input_turbo_period = "6"
```