# Welcome to the ArkOS-G80CA-MB wiki!

## Firmware
* Based on the ArkOS K36 Firmware with a modified Panel 8 and Panel 9 DTB file for the function button and 1512Mhz max speed.

## Firmware Installation
1. Download the image from the [releases](https://github.com/southoz/ArkOS-G80CA-MB/releases) 
<center><img width="401" height="103" alt="image" src="https://github.com/user-attachments/assets/ebef4832-3180-47e1-93b8-95a1f58cb18e" /></centre>


2. Decompress it with [7-Zip](https://7-zip.org/download.html)
<img width="527" height="136" alt="image" src="https://github.com/user-attachments/assets/d3c17020-1d15-4445-b15e-b3a410140bae" />


3. Optionally check the extracted image SHA 1 hash
<img width="725" height="124" alt="image" src="https://github.com/user-attachments/assets/54401f6e-497a-4df7-8c97-816a76eeedf8" />


4. Recommend using [Balena Etcher](https://etcher.balena.io/) to flash the extracted image to an SD Card 16GB or Greater.
<img width="498" height="316" alt="image" src="https://github.com/user-attachments/assets/954dc679-7d41-41eb-8627-d8dfe4f08583" />


5. If on a Panel 9 device:
* Copy the dtb file [rf3536k4ka.dtb.panel9fnfix.1512MHz](https://github.com/southoz/ArkOS-G80CA-MB/blob/main/DTB/Panel%209/rf3536k4ka.dtb.panel9fnfix.1512MHz) to the BOOT Partition, 
* Delete the Panel 8 dtb file called rf3536k4ka.dtb
* Rename the Panel 9 dtb from rf3536k4ka.dtb.panel9fnfix.1512Mhz to rf3536k4ka.dtb
<img width="632" height="113" alt="image" src="https://github.com/user-attachments/assets/6325790e-de05-4db5-b921-e4501caca27c" />


6. Install the SD-Card into the right-hand TF Slot and power on.

7. Installation will take around 1 to 2 minutes to set up the SD card and expand the Roms Partition

8. Recommend storing your ROMs on a second SD card in the left-hand SD card slot so you don't have to copy them during a firmware update. This card will be automatically recognised and mounted during firmware installation:
* Format the second card as exFAT
* Name the new SD-Card EASYROMS
* Extract the contents of [EASYROMS.zip](https://drive.google.com/file/d/1Tkn4rv_trnzZfxxZE23sAd3qW1402fxI/view?usp=sharing) to the new card.
* If needed, force the device to use the second card from Emulationstation, Options -> Advanced -> Switch to SD2 for ROMs

## Firmware Enhancements
* Focus on speed.
* Cleanup of unused emulators, cores, scripts, logs, etc
* Added the function button to enable emulator menu access and emulationstation brightness control. 

## G80CA-MB Limitations

* Wireless is restricted by the limitations of output current on the OTG port. I have tried multiple adapters, but they keep disconnecting in the dmesg outputs
* RTL8188EU drivers are included within the kernel
* Volume is low, needs to be above 50%.
* Battery charge indicators on the LED are hit and miss; the device will charge to 100% when running off the kernel

## Helpful hints
* Black Screen - Hold the power button for 10 seconds, release, then push for 2 seconds.
* I used the wrong DTB, and now my screen has fuzzy lines around the border - Power off, remove the battery, wait 10 minutes, then try with the correct DTB.

## SDL Joystick Details
| Raw Joystick Button | Standard GameController Name (what games see) | Typical Physical Location on "play_joystick" | Notes / Seen in log? |
|----------------------|------------------------------------------------|-------------------------------------------------------------|----------------------|
| button 00           | a                                              | A (bottom, green/cross)                                    | Yes                 |
| button 01           | b                                              | B (right, red/circle)                                      | Yes                 |
| button 02           | x                                              | X (left, blue/square)                                      | Yes                 |
| button 03           | y                                              | Y (top, yellow/triangle)                                   | Yes                 |
| button 04           | leftshoulder                                   | L1 / Left bumper                                           | Yes                 |
| button 05           | rightshoulder                                  | R1 / Right bumper                                          | Yes                 |
| button 06           | lefttrigger (as axis 04)                       | Left lower trigger (digital on/off)                        | Yes                 |
| button 07           | righttrigger (as axis 05)                      | Right lower trigger (digital on/off)                       | Yes                 |
| button 08           | back                                           | Select / Back / View                                       | Yes                 |
| button 09           | start                                          | Start / Options                                            | Yes                 |
| button 11           | leftstick                                      | Left analog stick press                                    | Yes                 |
| button 12           | rightstick                                     | Right analog stick press                                   | Yes                 |
| button 13           | — (not mapped)                                 | **Central logo / Home / Guide / Mode button**              | **Yes — unmapped**  |
| button 14           | dpup                                           | D-pad Up                                                   | Yes                 |
| button 15           | dpdown                                         | D-pad Down                                                 | Yes                 |
| button 16           | dpleft                                         | D-pad Left                                                 | Yes                 |
| button 17           | dpright                                        | D-pad Right                                                | Yes                 |

### Analog Axes Reference Table

| Stick Part       | Standard GameController Name | Raw Joystick Axis | Axis Index | Values (positive/negative) | Typical Behavior / Notes |
|-------------------|--------------------------------|-------------------|------------|--------------------------------------------|--------------------------|
| **Left Stick Horizontal** | `leftx` (axis 00)            | axis 00          | 00        | +32767, -32768 | Left ↔ Right |
| **Left Stick Vertical**   | `lefty` (axis 01)            | axis 01          | 01        | +32767, -32768 | Up ↓ Down |
| **Right Stick Horizontal**| `rightx` (axis 02)           | axis 02          | 02        | +32767, -32768 | Left ↔ Right |
| **Right Stick Vertical**  | `righty` (axis 03)           | axis 03          | 03        | +32767, -32768 | Up ↓ Down |
