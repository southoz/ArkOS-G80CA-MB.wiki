## Emulator Details

| Emulator| [lzdoom](https://github.com/mupen64plus) |
|-------------|------------------------------|
| Version | 2.0 |
| Plugin | Rice |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#doom) |
| EASYROMS Folder | doom |
| Linux Path | /roms/doom |

***
## Controls
![](https://github.com/user-attachments/assets/aab1e152-9c08-498f-898f-d782caf3d44a)

### Emulator Game Controls

| N64 | G80CA-MB |
|-----------|------------------------------|
| A Button | B Button (Bottom) |
| B Button | Y Button (Left) |
| Left Sholder | L2 Button |
| Left Trigger | L1 Button |
| Right Sholder | R1 Button |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |
| C Button Up | Left Analogue Up |
| C Button Down | Left Analogue Down |
| C Button Left | Left Analogue Left |
| C Button Right | Left Analogue Right |

### Emulator Controls
| Action | Key/Combination |
|--------------|------------------------------|
| Pause  |Function | 
| Quit | Start + Select | 
| Save State | Select + B Button | 
| Load State | Select + A Button |
| Next State | Select + Y Button | 
| Gameshark | Select + X Button |

*** 

## Files and configuration
### Directories

### Sample.ini

```
; G80AC-MB R36S Clone
[play_joystick]
plugged = True
mouse = False
AnalogDeadzone = 4096,4096
AnalogPeak = 32768,32768
DPad U = "button(14)"
DPad D = "button(15)"
DPad R = "button(17)"
DPad L = "button(16)"
Start = "button(9)"
Z Trig = "button(4)"
B Button = "button(3)"
A Button = "button(1)"
C Button U = "axis(3+)"
C Button D = "axis(3-)"
C Button R = "axis(2+)"
C Button L = "axis(2-)"
R Trig = button(5)
L Trig = button(6)
Mempak switch = button(2)
Rumblepak switch =
# Analog axis configuration mappings
X Axis = button(16,17)axis(0-,0+)
Y Axis = button(14,15)axis(1-,1+)

```

### /home/ark/.config/mupen64plus/mupen64plus.cfg
```
TBA
```

### Start Script

/usr/local/bin/doom.sh

```
#!/bin/bash

if [[ $1 == "standalone" ]]; then
        directory=$(dirname "$2" | cut -d "/" -f2)
        sudo /usr/local/bin/doomkeydemon.py &
        if [ ".$(echo "$2"| cut -d. -f2)" == ".sh" ] || [ ".$(echo "$2"| cut -d. -f2)" == ".SH" ]; then
        dos2unix "${2}"
        "$2"
        elif [ ".$(echo "$2"| cut -d. -f2)" == ".doom" ] || [ ".$(echo "$2"| cut -d. -f2)" == ".DOOM" ]; then
          IWAD=""; MODS=""; DEH=""; SAVE=""; CONF=""; PARAMS=""; DOOM_BASE_DIR="/$directory/doom/"
          dos2unix "${2}"
          while IFS== read -r key value; do
            if [ "$key" == "IWAD" ]; then IWAD+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "MOD" ]; then MODS+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "CONF" ]; then CONF+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "SAVE" ]; then SAVE+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "DEH" ]; then DEH+=" ${DOOM_BASE_DIR}${value}"
            fi
          done < "${2}"
          if [ "$IWAD" ]; then PARAMS+=" -iwad ${IWAD:1}"; fi
          if [ "$MODS" ]; then PARAMS+=" -file ${MODS:1}"; fi
          if [ "$SAVE" ]; then PARAMS+=" -savedir ${SAVE:1}"; fi
          if [ "$CONF" ]; then PARAMS+=" -config ${CONF:1}"; fi
          if [ "$DEH" ]; then PARAMS+=" -deh ${DEH:1}"; fi
          /opt/lzdoom/lzdoom ${PARAMS:1}
        else
        /opt/lzdoom/lzdoom -iwad "$2"
        fi
        sudo killall python3
        sudo systemctl restart oga_events &
elif [[ $1 == "standalone-gzdoom" ]]; then
        directory=$(dirname "$2" | cut -d "/" -f2)
        sudo /usr/local/bin/doomkeydemon.py &
        if [ ".$(echo "$2"| cut -d. -f2)" == ".sh" ] || [ ".$(echo "$2"| cut -d. -f2)" == ".SH" ]; then
        dos2unix "${2}"
        "$2"
        elif [ ".$(echo "$2"| cut -d. -f2)" == ".doom" ] || [ ".$(echo "$2"| cut -d. -f2)" == ".DOOM" ]; then
          IWAD=""; MODS=""; DEH=""; SAVE=""; CONF=""; PARAMS=""; DOOM_BASE_DIR="/$directory/doom/"
          dos2unix "${2}"
          while IFS== read -r key value; do
            if [ "$key" == "IWAD" ]; then IWAD+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "MOD" ]; then MODS+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "CONF" ]; then CONF+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "SAVE" ]; then SAVE+=" ${DOOM_BASE_DIR}${value}"
            elif [ "$key" == "DEH" ]; then DEH+=" ${DOOM_BASE_DIR}${value}"
            fi
          done < "${2}"
          if [ "$IWAD" ]; then PARAMS+=" -iwad ${IWAD:1}"; fi
          if [ "$MODS" ]; then PARAMS+=" -file ${MODS:1}"; fi
          if [ "$SAVE" ]; then PARAMS+=" -savedir ${SAVE:1}"; fi
          if [ "$CONF" ]; then PARAMS+=" -config ${CONF:1}"; fi
          if [ "$DEH" ]; then PARAMS+=" -deh ${DEH:1}"; fi
          /opt/gzdoom/gzdoom ${PARAMS:1} +gl_es 1 +vid_preferbackend 3 +cl_capfps 0
        else
        /opt/gzdoom/gzdoom -iwad "$2" +gl_es 1 +vid_preferbackend 3 +cl_capfps 0
        fi
        sudo killall python3
        sudo systemctl restart oga_events &
else
  /usr/local/bin/"$1" -L /home/ark/.config/"$1"/cores/"$2"_libretro.so "$3"
fi
```
