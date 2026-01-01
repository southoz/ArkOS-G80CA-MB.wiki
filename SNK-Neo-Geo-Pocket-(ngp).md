## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-|-|
| Core | Beetle NeoPop |
| Core Name | [lr-mednafen-ngp (aka lr-beetle-ngp)](https://docs.libretro.com/library/beetle_neopop/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#neo-geo-pocket) |
| EASYROMS Folder | ngp |
| Linux Path | /roms/ngp |
| Shader | lcd-grid-v2 |
| Overlay| gb-4k.cfg |

***

## Controls

![](https://docs.libretro.com/image/controller/ngp.png)

### Emulator Game Controls

| Neo Geo Pocket | G80CA-MB |
|-|-|
| B Button | A Button (Right) |
| A Button | B Button (Bottom) |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Option | Start Button |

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
/home/ark/.config/retroarch/config/Beetle NeoPop/ngp.cfg

```
spect_ratio_index = "21"
input_overlay = "~/.config/retroarch/overlay/borders/gb-4k.cfg"
input_overlay_aspect_adjust_landscape = "0.270000"
input_overlay_enable = "true"
input_overlay_opacity = "1.000000"
input_overlay_scale_landscape = "1.854999"

```

### Directory Content Shader
/home/ark/.config/retroarch/config/Beetle NeoPop/ngp.glslp

```
#reference "../../shaders/shaders_glsl/handheld/lcd-grid-v2.glslp"
RSUBPIX_R = "0.450000"
RSUBPIX_G = "0.440000"
RSUBPIX_B = "0.385000"
GSUBPIX_R = "0.450000"
GSUBPIX_G = "0.440000"
GSUBPIX_B = "0.385000"
BSUBPIX_R = "0.450000"
BSUBPIX_G = "0.440000"
BSUBPIX_B = "0.385000"
gain = "1.450000"
gamma = "1.500000"
outgamma = "1.500000"
blacklevel = "0.080000"
ambient = "0.380000"
BGR = "1.000000"
```

