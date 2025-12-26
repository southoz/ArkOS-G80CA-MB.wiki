## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-------------|------------------------------|
| Core | Gambatte |
| Core Name | Gambatte |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#game-boy) |
| EASYROMS Folder | gb |
| Linux Path | /roms/gb |
| BIOS File | /bios/gb_bios.bin |
| Shader | lcd-grid-v2 |
| Overlay| gb-4k.cfg |

***

## Controls

![](https://docs.libretro.com/image/controller/gb.png)

### Emulator Game Controls

| Gameboy | G80CA-MB |
|-|-|
| A Button | A Button (Right) |
| B Button | B Button (Bottom) |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |
| Select | Select Button |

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

### Gambatte Core Options 
/home/ark/.config/retroarch/retroarch-core-options.cfg

```
NA
```

### Gambatte Directory Configuration 
/home/ark/.config/retroarch/config/Gambatte/gb.cfg

```
aspect_ratio_index = "21"
custom_viewport_height = "576"
input_overlay = "~/.config/retroarch/overlay/borders/gb-4k.cfg"
input_overlay_aspect_adjust_landscape = "0.320000"
input_overlay_enable = "true"
input_overlay_opacity = "0.950000"
input_overlay_scale_landscape = "1.880000"
```

### Gambatte Directory Shader
/home/ark/.config/retroarch/config/Gambatte/gb.glslp

```
#reference "../../shaders/shaders_glsl/handheld/lcd-grid-v2.glslp"
RSUBPIX_R = "0.350000"
RSUBPIX_G = "0.600000"
RSUBPIX_B = "0.250000"
GSUBPIX_R = "0.350000"
GSUBPIX_G = "0.700000"
GSUBPIX_B = "0.250000"
BSUBPIX_R = "0.350000"
BSUBPIX_G = "0.600000"
BSUBPIX_B = "0.250000"
gain = "1.000000"
gamma = "2.300000"
outgamma = "2.300000"
blacklevel = "0.150000"
ambient = "0.200000"
BGR = "1.000000"
```