## Emulator Details

| Emulator| [Retroarch](https://github.com/hrydgard/ppsspp) |
|-|-|
| Core | Beetle Wonderswan |
| Core Name | [lr-mednafen-wswan (aka lr-beetle-wswan)](https://docs.libretro.com/library/beetle_cygne/) |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#wonderswan) |
| EASYROMS Folder | wonderswan |
| Linux Path | /roms/wonderswan |
| Shader | lcd-grid-v2 |
| Overlay| gb-4k.cfg |

***

## Controls
<p align="center">
<img width="600" height="425" alt="image" src="https://github.com/user-attachments/assets/761de1fd-acad-4e2f-b241-2ecf1ca60fd5" />
</p>

### Emulator Game Controls

| Wonderswan | G80CA-MB |
|-|-|
| B Button | A Button (Right) |
| A Button | B Button (Bottom) |
| X Cursor Up | D-Pad Up |
| X Cursor Down | D-Pad Down |
| X Cursor Left | D-Pad Left |
| X Cursor Right | D-Pad Right |
| Y Cursor Up | R2 |
| Y Cursor Down | L2 |
| Y Cursor Left | L1 |
| Y Cursor Right | R1 |
| Start | Start Button |
| Rotate Screen / D Pad select | Select Button |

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
wswan_60hz_mode = "enabled"
wswan_frameskip = "disabled"
wswan_frameskip_threshold = "33"
wswan_gfx_colors = "16bit"
wswan_mono_palette = "default"
wswan_rotate_display = "manual"
wswan_rotate_keymap = "auto"
wswan_sound_low_pass = "disabled"
wswan_sound_sample_rate = "44100"
```

### Core Configuration Directory Overides
/home/ark/.config/retroarch/config/Beetle Wonderswan/wonderswan.cfg

```
aspect_ratio_index = "22"
input_overlay = "~/.config/retroarch/overlay/borders/gba-4k.cfg"
input_overlay_aspect_adjust_landscape = "0.370000"
input_overlay_enable = "true"
input_overlay_opacity = "1.000000"
input_overlay_scale_landscape = "1.440000"

```

### Directory Content Shader
/home/ark/.config/retroarch/config/Beetle Wonderswan/wonderswan.glslp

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

