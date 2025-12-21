# Welcome to the ArkOS-G80CA-MB wiki!

## G80CA-MB Limitations
* The Function Button does not work. Should be mapped in the DTB from play_joystick to zed_keyboard, but when adding a 19th button and trying all the spare gpio pins, it never responds, crashes the system, or stops the control pad from working.
* Wireless is restricted by the limitations of output current on the OTG port. I have tried multiple adapters,  they keep disconnecting in the dmesg outputs
* RTL8188EU drivers are included within the kernel
* Volume is low, needs to be above 50% and DTB does not contain an audio node.

## Firmware
* Based off the ArkOS K36 Firmware with Pannel 8 DTB file