Due to the G80CA controller's setup, using PortMaster presents challenges: 
- The default controller configurations don't work
- The ports aren't tuned for use on a low-power RK3326 device. 

The Ports pack has been released to enable access to some of the gems available to the G80CA. There is an intent to add more over time. As some games require customised firmware, the firmware version is important.

To install, copy the contents / required ports and launch script of the Port Pack Zip to the ports folder on the EASYROMS partition.

[Ports Pack 31122005 Download](https://drive.google.com/file/d/1_RJQNBR_MVWNhaUDOuVX-csVzuvG4Dyi/view?usp=sharing) - Requires Firmware 30122025 for Ships of Harkinan

## Ports

* [Perfect Dark (perfectdark)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#perfect-dark-perfectdark)
* [Render96EX (render96ex)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#render96ex-render96ex)
* [Ship of Harkinan (soh)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#ship-of-harkinan-soh)
* [Ship of Harkinan 2 (soh2)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#ship-of-harkinan-2-soh2)
* [SpaghettiKart (spaghettikart)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#spaghettikart-spaghettikart)
* [Sonic 1 (sonic1)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#sonic-1-sonic1)
* [Sonic 2 (sonic2)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#sonic-2-sonic2)
* [Sonic CD (soniccd)](https://github.com/southoz/ArkOS-G80CA-MB/wiki/Ports-(ports)#sonic-cd-soniccd)

***

# Perfect Dark (perfectdark)

I went with modern console-like controls because of the port's flexibility.

**Game Controls**

| Perfect Dark | G80CA-MB |
|-----------|------------------------------|
| Use / Accept | A Button (Right) |
| Use / Cancel | B Button (Bottom) |
| Next Weapon | X Button (Top) |
| Fire Mode | L1 Button |
| Fire | R1 Button |
| Left Sholder | L2 Button |
| Right Sholder | R2 Button |
| Crouch | L3 Button |
| Aim Mode | R3 Button |
| D-Pad Up | D-Pad Up |
| Radial Menu | D-Pad Down |
| Previous Weapon | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Pause Menu | Start Button |
| Forward | Left Analogue Up |
| Back | Left Analogue Down |
| Straife Left | Left Analogue Left |
| Straife Right | Left Analogue Right |
| Look Up | Right Analogue Up |
| Look Down Down | Right Analogue Down |
| Left | Right Analogue Left |
| Right | Right Analogue Right |

***

# Render96EX (render96ex)

## Super Mario 64

**Game Controls**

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
| Analogue Up | Left Analogue Up |
| Analogue Down | Left Analogue Down |
| Analogue Left | Left Analogue Left |
| Analogue Right | Left Analogue Right |
| C Button Up | Right Analogue Up |
| C Button Down | Right Analogue Down |
| C Button Left | Right Analogue Left |
| C Button Right | Right Analogue Right |

**Menu Controls**

| Action | Key/Combination |
|--------------|------------------------------|
| Quit | Start + Select | 

*** 

# Ship of Harkinan (soh)

## The Legend of Zelda: Ocarina of Time

- There is a bug in the binary that prevents it from working with save states, as exFat doesn't support symbolic links; the Saves folder is mounted to ~/.local during gameplay.

**Game Controls**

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
| Analogue Up | Left Analogue Up |
| Analogue Down | Left Analogue Down |
| Analogue Left | Left Analogue Left |
| Analogue Right | Left Analogue Right |
| C Button Up | Right Analogue Up |
| C Button Down | Right Analogue Down |
| C Button Left | Right Analogue Left |
| C Button Right | Right Analogue Right |

**Menu Controls**

- The menu navigation with the controller is complex. Think of it as levels, and to move between the areas, you need to go back up a level and then go back down a level.

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | A Button (Right) | 
| Menu Back | B Button (Bottom) | 
| Quit | Start + Select | 

***

# Ship of Harkinan 2 (soh2)

## The Legend of Zelda: Majora's Mask

**Game Controls**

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
| Analogue Up | Left Analogue Up |
| Analogue Down | Left Analogue Down |
| Analogue Left | Left Analogue Left |
| Analogue Right | Left Analogue Right |
| C Button Up | Right Analogue Up |
| C Button Down | Right Analogue Down |
| C Button Left | Right Analogue Left |
| C Button Right | Right Analogue Right |

**Menu Controls**

- The menu navigation with the controller is complex. Think of it as levels, and to move between the areas, you need to go back up a level and then go back down a level.

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | A Button (Right) | 
| Menu Back | B Button (Bottom) | 
| Quit | Start + Select | 


*** 

# SpaghettiKart (spaghettikart)

## Mario Kart 64

**Game Controls**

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
| Analogue Up | Left Analogue Up |
| Analogue Down | Left Analogue Down |
| Analogue Left | Left Analogue Left |
| Analogue Right | Left Analogue Right |
| C Button Up | Right Analogue Up |
| C Button Down | Right Analogue Down |
| C Button Left | Right Analogue Left |
| C Button Right | Right Analogue Right |

**Menu Controls**

- The menu navigation with the controller is complex. Think of it as levels, and to move between the areas, you need to go back up a level and then go back down a level.

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | A Button (Right) | 
| Menu Back | B Button (Bottom) | 
| Quit | Start + Select | 

*** 

# Sonic 1 (sonic1)

## Sonic the Hedgehog

**Game Controls**

| Sonic | G80CA-MB |
|-----------|------------------------------|
| A Button | B Button (Bottom) |
| B Button | Y Button (Left) |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |


**Menu Controls**

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | Start Button | 
| Menu Back | Select Button | 
| Quit | Start + Select | 

*** 

# Sonic 2 (sonic2)

## Sonic the Hedgehog 2

**Game Controls**

| Sonic | G80CA-MB |
|-----------|------------------------------|
| A Button | B Button (Bottom) |
| B Button | Y Button (Left) |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |


**Menu Controls**

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | Start Button | 
| Menu Back | Select Button | 
| Quit | Start + Select | 

*** 

# Sonic CD (soniccd)

## Sonic the Hedgehog CD

**Game Controls**

| Sonic | G80CA-MB |
|-----------|------------------------------|
| A Button | B Button (Bottom) |
| B Button | Y Button (Left) |
| D-Pad Up | D-Pad Up |
| D-Pad Down | D-Pad Down |
| D-Pad Left | D-Pad Left |
| D-Pad Right | D-Pad Right |
| Start | Start Button |


**Menu Controls**

| Action | Key/Combination |
|--------------|------------------------------|
| Menu  | Start | 
| Menu Select | Start Button | 
| Menu Back | Select Button | 
| Quit | Start + Select | 

***  




