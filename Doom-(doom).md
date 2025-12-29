## Emulator Details

| Emulator| [lzdoom](https://github.com/drfrag666/lzdoom) |
|-------------|------------------------------|
| Version | Dec  5 2020|
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#doom) |
| EASYROMS Folder | doom |
| Linux Path | /roms/doom |

***
## Controls

### Emulator Game Controls

| Doom| G80CA-MB |
|-----------|------------------------------|
| Crouch | A Button (Right) |
| Jump | B Button (Bottom) |
| Inventory Use | X Button (Top) |
| Use/Open | L1 Button |
| Fire | R1 Button |
| Alt Fire | L2 Button |
| Reload | R2 Button |
| Inventory Use | D-Pad Up |
| Inventory Next | D-Pad Down |
| Previous Weapon | D-Pad Left |
| Next Weapon | D-Pad Right |
| Centre View | Select Button |
| Map | Start Button |
| Foward | Left Analogue Up |
| Back | Left Analogue Down |
| Straife Left | Left Analogue Left |
| Straife Right | Left Analogue Right |
| Look Up | Right Analogue Up |
| Look Down | Right Analogue Down |
| Left | Right Analogue Left |
| Right | Right Analogue Right |

### Emulator Controls
| Action | Key/Combination |
|-|-|
| Menu  | Function | 
| Quit | Start + Select | 
| Select | B Button (Bottom) |
| Back | A Button (Right) |
| Menu Up | Left Analogue Up |
| Menu Down | Left Analogue Down |
| Menu Left | Left Analogue Left |
| Menu Right | Left Analogue Right |

*** 

## Files and configuration
### Directories

### Doom Controls
Subset of /home/ark/.config/lzdoom/lzdoom.ini

```
[Doom.Bindings]
1=slot 1
2=slot 2
3=slot 3
4=slot 4
5=slot 5
6=slot 6
7=slot 7
8=slot 8
9=slot 9
0=slot 0
`=toggleconsole
Joy1=+crouch
Joy2=+jump
Joy3=invuse
Joy5=+use
Joy6=+attack
Joy7=+altattack
joy8=+reload
Joy9=centerview
Joy10=togglemap
Joy12=+speed
Joy13=turn180
Joy14=menu_main
Joy15=invuse
Joy16=invnext
Joy17=weapprev
Joy18=weapnext
POV1Up=+forward
POV1Right=+right
POV1Down=+back
POV1Left=+left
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
