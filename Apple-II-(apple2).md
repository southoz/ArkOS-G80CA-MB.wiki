## Emulator Details

| Emulator| [linapple](https://github.com/linappleii/linapple) |
|-------------|------------------------------|
| Version | TBA |
| Backend | Custom SDL2 /opt/linapple/libs |
| ArkOS Details | [Christians GitHub](https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information#apple-ii) |
| EASYROMS Folder | apple2 |
| Linux Path | /roms/apple2 |

***

## Controls

![](https://photos5.appleinsider.com/gallery/35247-93685-000-lead-Apple-II-xl.jpg)

### Emulator Game Controls

| Apple II | G80CA-MB |
|-------------|------------------------------|
| Joystick Fire 2 | A Button (Right) |
| Joystick Fire 1 | B Button (Bottom) |
| Keyboard Return | X Button (Top) |
| Keyboard Space | Y Button (Left) |
| Keyboard 1 | L1 Button |
| Keyboard 2 | R1 Button |
| Keyboard n | L2 Button |
| Keyboard y | R2 Button |
| Keyboard j | L3 Button |
| Pause | R3 Button |
| Keyboard Escape | Start Button |
| F3 - Open Disk Select | Select Button |
| F1 - Help Menu | Function Button |
| Joystick Up | D-Pad Up |
| Joystick Down | D-Pad Down |
| Joystick Left | D-Pad Left |
| Joystick Right | D-Pad Right |
| Joystick Up | Left Analogue Up |
| Joystick Down | Left Analogue Down |
| Joystick Left | Left Analogue Left |
| Joystick Right | Left Analogue Right |
| Keyboard a | Right Analogue Up |
| Keyboard z | Right Analogue Down |
| numpad4 | Right Analogue Left |
| numpad6 | Right Analogue Right |

*** 

## Emulator options

### Controls Configuration 
/opt/linapple/controls/linapple.gptk

```
guide = f1
back = f3
start = esc
a = \"
b = \"
x = enter
y = space
l1 = 1
l2 = n
l3 = j
r1 = 2
r2 = y
r3 = pause
up = up
down = down
left = left
right = right
left_analog_up = \"
left_analog_down = \"
left_analog_left = \"
left_analog_right = \"
right_analog_up = a
right_analog_down = z
right_analog_left = numpad4
right_analog_right = numpad6
```

### Disk Configuration 
/opt/linapple/conf/normaljoy.conf

```
# LINAPPLE CONFIGURATION FILE
#
# Configuration file used by LinApple 2.0 and above. LinApple is an
# Apple][ (Apple 2) emulator for Linux and other POSIX systems with SDL
# support.
#
# Please remember:
#   - all lines beginning with '#' are considered comments.
#   - all values are CASE SENSITIVE, you should not use, for example,
#     'joystick 0' instead of 'Joystick 0'.
#
########################################################################
# Determine machine type:
#
#       0 - old Apple][       - right out of the hands of Steve Wozniak and
#                           Steve Jobs in far 1977? year.
#       1 - Apple][+          - same as Apple][ with somewhat improved
#                           functionality.
#       2 - Apple//e          - The improved Apple//e with original 6502 CPU
#                           and 80-column mode.
#       3 - Apple//e enhanced - The enhanced Apple//e, providing a newer
#                           65C02 CPU and improved ROMs.
# Default is 3.

        Computer Emulation = 3

########################################################################
# "Keyboard Type" specifies which type of keyboard and video ROM to
# emulate (video ROM can only be switched on Apple IIe and enhanced).
#
# Possible values are:
#   0 - automatic: type selected according to system language.
#       (US-keyboard is selected when system language is not supported.)
#   1 - US QWERTY keyboard/video ROM.
#   2 - UK QWERTY keyboard/video ROM (only pound character vs '#'
#       differs).
#   3 - French AZERTY keyboard/video ROM.
#   4 - German QWERTZ keyboard/video ROM.
#   5 - Spanish ES QWERTY keyboard | US video ROM.
#
# Note: Support of German/French keyboard layouts currently requires the
# host machine to also use a German QWERTZ or French AZERTY keyboard
# layout respectively.
#
# Default is 0.

        Keyboard Type = 0

########################################################################
# "Keyboard Rocker Switch" specifies the intial setting of the keyboards
# character set rocker switch (only supported by Apple IIe and enhanced
# when a non-US keyboard layout is enabled). The rocker switch may be
# toggled at run-time (see help).
#
# Possible values are:
#   0 - US-layout is enabled at start-up.
#   1 - Local language is selected at start-up (see "Keyboard Type").
#
# Default is 0.

        Keyboard Rocker Switch = 0

########################################################################
# Sound Emulation:
#
# Possible values are:
#   0 - none
#   1 - use SDL Audio for sounds
#
# Default is 1.

        Sound Emulation = 1

########################################################################
# Soundcard Type means what do you want to use in Slot7 as a sound card:
#
#       0       - uninit (?)
#       1       - nothing - disable sound card in Slot 4
#       2       - use Mockingboard in Slot 4 (Mockingboard is like SoundBlaster
#         for PC, if you hear about it)
#       3       - use Phasor in Slot 4. Phasor is also a sort of ancient sound
#         cards. Ahhh, what sounds they have!!!
#
# Default is 2.
#
# But, please, remember that currently Mockingboard/Phasor support has
# not been fully implemented in linapple. I need some help for this to
# port it from AppleWin. ^_^

        Soundcard Type = 2

########################################################################
# Joysticks, those sticks of joy! There may be 2 joysticks at the same
# time.
#
# Possible values are:
#       0       - joystick disabled
#       1       - use PC joystick #1 or #2, for corresponding joystick
#       2       - Keyboard standard
#       3       - Keyboard centered
#   4   - Use mouse as a joystick. Rather interesting thing, try it.
#         Useful in Fantavision(tm) by Broderbund Software
#
# When joysticks are used as a keyboard, they are stuck to Numpad keys
# (1-9 - axis movement, 0 - button1, . - button2) when centered used,
# axis of joystick will be centered after releasing any cursor (Numpad
# 1..9) key. Otherwise it assumed to be pressed always.
#
# Default values are 2 for Joystick 0, and 0 for Joystick 1.

        Joystick 0 = 1
        Joystick 1 = 0

# For Joysticks you can define which Joystick index number, axis number,
# and buttons.
#
# Default for Joystick 1 is index 0, axis 0 and 1, buttons 0 and 1.
# Default for Joystick 2 is index 1, axis 0 and 1, button 0.

        Joy0Index   = 0
        Joy1Index   = 1
        Joy0Button1     = 1
        Joy0Button2     = 0
        Joy1Button1     = 0
        Joy0Axis0   = 0
        Joy0Axis1   = 1
        Joy1Axis0   = 0
        Joy1Axis1   = 1

# For Joysticks you can invert X and/or Y axes.
#
# Default is 0 for normal operation and 1 to invert.
# The sticks on the RG351P, RG351M and RG351V units are backwards and
# need both of these to be set to 1 for correct orientation.

  JoyInvertX = 0
  JoyInvertY = 0

# Enable Quitting the program with by pressing two joystick buttons at
# the same time. Default is disabled, default buttons are 8 and 9.

        JoyExitEnable   = 0
        JoyExitButton0  = 8
        JoyExitButton1  = 9

########################################################################
# Serial Port joins your Apple][ machine to any device through serial
# ports.
#
# Possible values are:
#   0        - disabled
#   1 to 100 - which means device /dev/ttyS0 to /dev/ttyS99 relatively
#
# Default is 0, disabled. Needs testing.

        Serial Port     = 0

########################################################################
# Emulation Speed is speed of emulator.
#
# Possible values are:
#   0  - lowest speed, till
#   40 - fastest
#
# Default is 10 (normal speed - 1 MHz)

        Emulation Speed = 10

#########################################################################
# Enhance Disk Speed says if the disk spinning should be equal to the
# host machine instead of as in real Apple][ computer.
#
# Possible values are:
#   0 - yes, the disk spinning speed is like in real Apple][
#       1 - use enhanced disk speed
#
# Default is 1.

        Enhance Disk Speed = 1

########################################################################
# Video Emulation:
# Please, remember that you always can change it using F9 key in
# emulator.
#
# Possible values are:
#       0       - use monochrome screen with given color as white (see below
#         Monochrome Color section)
#
# Color modes, which names speak for themselves.
#       1       - Color Standard
#       2       - Color Text Optimized
#       3       - Color TV emulation
#       4       - Color Half-Shift
#
# Monochrome modes with predefined monochrome colors
#       5       - Monochrome Amber
#       6       - Monochrome Green
#       7       - Monochrome White
#
# Default is 1.

        Video Emulation = 1

########################################################################
# Monochrome Color:
# Define monochrome color that suit you best here. Color is defined as
# #RRGGBB, where RR is 2 digits for Red color intensity, GG is the same
# for Green color, and BB for Blue. All digits are in HEX-format, 0-9
# and A-F.
#
# Default is #C0C0C0.

        Monochrome Color = #C0C0C0

########################################################################
# Singlethreaded:
# By default, a large share of the emulator's drawing code processing is
# performed on a separate thread, probably in a different core.
# Singlethreaded forces the old behavior.
#
# Possible values are:
#   0 - Turn off for most modern notebook or desktop computers.
#   1 - Turn on for low-resource lightweight platforms.
#
# Default is 0.

    Singlethreaded = 0

########################################################################
# Mouse in slot 4. Yes, old Apples][ have it! First they saw it in Xerox
# Development Center.
#
# Possible values are:
#   0 - off
#   1 - on
#
# Remember that you can not use Mouse and Mockingboard/Phasor at the
# same time, because they use the same slot (#4). So, before enabling
# mouse support in your machine, switch off Mockingboard (see section
# above).
#
# Default is 0.

        Mouse in slot 4 = 0

########################################################################
# Parallel printer:
# Parallel printer allows you to print any DOS3.3 or Applesoft Basic(tm)
# output to specified file (after PR#1 at DOS3.3 prompt).
#
# Default is Printer.txt in working directory (which is set inside
# linapple bin).

        Parallel Printer Filename =

# Printer timeout allows you to set the timeout in seconds after which
# the printer file is closed when no more printing activity is detected.
#
# Default is 10 seconds.

        Printer idle limit = 10

# Append to printer file:
#
# Possible values are:
#   0 - overwrite an existing printer file
#   1 - always append to an existing printer file
#
# Default is 1.

        Append to printer file = 1

########################################################################
# HDD - Hard Disk Device for Apple][
#
# Possible values are:
#   0 - no Harddisk support
#   1 - yes, give that Harddisk!
#
# Remember that hard disk images for Apple][ are in .HDV format as a
# rule (with .hdv extensions). Hard disk uses Slot 7 in Apple][. So, to
# access it use something like '] PR#7' at Applesoft Basic(tm) prompt.
#
# Default is 0.

        Harddisk Enable = 0

# A ProDOS-compatible clock card
# To enable, give the slot# for which the card is to be inserted
# To disable, say "0" here.  (This card won't work in slot 0.)
#
# Default is 4.

        Clock Enable = 4

# HDV Starting Directory is the starting directory for choose HDV disk
# images.
#
# Default is your home directory (if not set).

        HDV Starting Directory =

# And you may also predefine hard disk images here, for 1 and 2
# correspondingly. Please, use Shift+F3 and Shift+F4 in emulator for
# change them in real time. Remember that values given here will be
# rewritten if you change them in emulator.
#
# Default is no HDV images.

        Harddisk Image 1 =
        Harddisk Image 2 =

########################################################################
# Slot 6 Directory:
# Starting directory for chosing Apple's disk images in slot 6 (usual
# slot for FDD 140Kb Apple's disks).
#
# Default is your home directory (if not set).

        Slot 6 Directory =

# You may also provide images to be inserted in 1 and 2 drive (D1 or D2)
# of Slot 6 at startup.
#
# Default is none. Starting with image named Master.dsk in current
# directory.
#
# To get access to the disk in second drive (D2), use something like
# '] CATALOG,D2' at Applesoft DOS(tm) prompt.

        Disk Image 1 =
        Disk Image 2 =

# The next parameter defines if you wish to auto-load these disk images
# in drives at startup!
#
# Default is 0 (Off), suggested: 1 (On).

        Slot 6 Autoload = 0

########################################################################
# Save State Filename
# File name for saving/loading state with keys F11 and F12 in emulator.
# You can choose it at runtime by pressing F11 (for saving) or F12 (for
# loading).
#
# Default is none.

        Save State Filename =

# SaveSate Directory is a directory where current states will be saved
# by using F11, F12 (or ALT+F11, ALT+F12 keys, or Ctrl+0..9,
# Ctrl+Shift+0..9).
#
# Default is none, which means your home directory.

        Save State Directory =

# Define if you wish to save state on exit and restore it at startup by
# the next parameter. Possible values are:
#   0 - off
#   1 - on
# When On, save state will be saved in Save State Filename at exit, and
# will be restored at startup.
#
# Default is 0.

        Save State On Exit = 0

########################################################################
# Functions at startup:
#
# Fullscreen mode:
#   0 - no (default)
#   1 - yes

        Fullscreen = 0

# Boot at Startup: if emulator should boot after starting up from Disk1
# in SLot 6. Booting at startup disables show logo.
#   0 - no (default)
#   1 - yes

        Boot at Startup = 0

# Show Leds while accessing disks (140Kb and HDD) or not.
#   0 - no
#   1 - yes (default)

        Show Leds = 1

########################################################################
# FTP Server - full path to default FTP server with Apple2 disk images
# FTP UserPass - user:password for accessing this server
# FTP Local Dir - path on local disk to store downloaded ftp files

# WARNING: FTP Local Dir should be existing directory with write access
#          either FTP won't work.
#
# NOTE: FTP Server MUST end with '/' sign either it won't work!
#       FTP Local Dir should not end with '/'.
#
# NOTE: Also there must be cache directory (e.g. directory named "cache"
#       inside FTP Local Dir where all downloaded directories are cached
#       for 3 days.

        FTP Server    = ftp://ftp.apple.asimov.net/pub/apple_II/images/games/
        FTP ServerHDD = ftp://ftp.apple.asimov.net/pub/apple_II/images/
        FTP UserPass  = anonymous:my-mail@mail.com
        FTP Local Dir =

########################################################################
# Screen properties
# Not all screen sizes can work in full screen mode, so be careful. Also
# if you are using not default mode, the speed of emulator can fall,
# which can be spotted on old machines.
#
# Screen factor is a zooming screen. Values less than 1.0 will make
# screen smaller and vice versa! Suggested values are 0.3 till 3.0.
#
# Default is 1.0 (560 x 384).

        Screen factor = 1.0

# If you want to enter Screen Width and Height directly, comment option
# "Screen factor" above (add # in front of it), and uncomment "Screen
# Width" and "Screen Height" bellow. For best results, use a height
# divisible by 192 to avoid more artifacts when using scanline video
# effects.

#       Screen Width  = 560
#       Screen Height = 384
```

### HDD Configuration Template
/opt/linapple/conf/hddtemplate.conf

```
# LINAPPLE CONFIGURATION FILE
#
# Configuration file used by LinApple 2.0 and above. LinApple is an
# Apple][ (Apple 2) emulator for Linux and other POSIX systems with SDL
# support.
#
# Please remember:
#   - all lines beginning with '#' are considered comments.
#   - all values are CASE SENSITIVE, you should not use, for example,
#     'joystick 0' instead of 'Joystick 0'.
#
########################################################################
# Determine machine type:
#
#       0 - old Apple][       - right out of the hands of Steve Wozniak and
#                           Steve Jobs in far 1977? year.
#       1 - Apple][+          - same as Apple][ with somewhat improved
#                           functionality.
#       2 - Apple//e          - The improved Apple//e with original 6502 CPU
#                           and 80-column mode.
#       3 - Apple//e enhanced - The enhanced Apple//e, providing a newer
#                           65C02 CPU and improved ROMs.
# Default is 3.

        Computer Emulation = 3

########################################################################
# "Keyboard Type" specifies which type of keyboard and video ROM to
# emulate (video ROM can only be switched on Apple IIe and enhanced).
#
# Possible values are:
#   0 - automatic: type selected according to system language.
#       (US-keyboard is selected when system language is not supported.)
#   1 - US QWERTY keyboard/video ROM.
#   2 - UK QWERTY keyboard/video ROM (only pound character vs '#'
#       differs).
#   3 - French AZERTY keyboard/video ROM.
#   4 - German QWERTZ keyboard/video ROM.
#   5 - Spanish ES QWERTY keyboard | US video ROM.
#
# Note: Support of German/French keyboard layouts currently requires the
# host machine to also use a German QWERTZ or French AZERTY keyboard
# layout respectively.
#
# Default is 0.

        Keyboard Type = 0

########################################################################
# "Keyboard Rocker Switch" specifies the intial setting of the keyboards
# character set rocker switch (only supported by Apple IIe and enhanced
# when a non-US keyboard layout is enabled). The rocker switch may be
# toggled at run-time (see help).
#
# Possible values are:
#   0 - US-layout is enabled at start-up.
#   1 - Local language is selected at start-up (see "Keyboard Type").
#
# Default is 0.

        Keyboard Rocker Switch = 0

########################################################################
# Sound Emulation:
#
# Possible values are:
#   0 - none
#   1 - use SDL Audio for sounds
#
# Default is 1.

        Sound Emulation = 1

########################################################################
# Soundcard Type means what do you want to use in Slot7 as a sound card:
#
#       0       - uninit (?)
#       1       - nothing - disable sound card in Slot 4
#       2       - use Mockingboard in Slot 4 (Mockingboard is like SoundBlaster
#         for PC, if you hear about it)
#       3       - use Phasor in Slot 4. Phasor is also a sort of ancient sound
#         cards. Ahhh, what sounds they have!!!
#
# Default is 2.
#
# But, please, remember that currently Mockingboard/Phasor support has
# not been fully implemented in linapple. I need some help for this to
# port it from AppleWin. ^_^

        Soundcard Type = 2

########################################################################
# Joysticks, those sticks of joy! There may be 2 joysticks at the same
# time.
#
# Possible values are:
#       0       - joystick disabled
#       1       - use PC joystick #1 or #2, for corresponding joystick
#       2       - Keyboard standard
#       3       - Keyboard centered
#   4   - Use mouse as a joystick. Rather interesting thing, try it.
#         Useful in Fantavision(tm) by Broderbund Software
#
# When joysticks are used as a keyboard, they are stuck to Numpad keys
# (1-9 - axis movement, 0 - button1, . - button2) when centered used,
# axis of joystick will be centered after releasing any cursor (Numpad
# 1..9) key. Otherwise it assumed to be pressed always.
#
# Default values are 2 for Joystick 0, and 0 for Joystick 1.

        Joystick 0 = 1
        Joystick 1 = 0

# For Joysticks you can define which Joystick index number, axis number,
# and buttons.
#
# Default for Joystick 1 is index 0, axis 0 and 1, buttons 0 and 1.
# Default for Joystick 2 is index 1, axis 0 and 1, button 0.

        Joy0Index   = 0
        Joy1Index   = 1
        Joy0Button1     = 1
        Joy0Button2     = 0
        Joy1Button1     = 0
        Joy0Axis0   = 0
        Joy0Axis1   = 1
        Joy1Axis0   = 0
        Joy1Axis1   = 1

# For Joysticks you can invert X and/or Y axes.
#
# Default is 0 for normal operation and 1 to invert.
# The sticks on the RG351P, RG351M and RG351V units are backwards and
# need both of these to be set to 1 for correct orientation.

  JoyInvertX = 0
  JoyInvertY = 0

# Enable Quitting the program with by pressing two joystick buttons at
# the same time. Default is disabled, default buttons are 8 and 9.

        JoyExitEnable   = 0
        JoyExitButton0  = 8
        JoyExitButton1  = 9

########################################################################
# Serial Port joins your Apple][ machine to any device through serial
# ports.
#
# Possible values are:
#   0        - disabled
#   1 to 100 - which means device /dev/ttyS0 to /dev/ttyS99 relatively
#
# Default is 0, disabled. Needs testing.

        Serial Port     = 0

########################################################################
# Emulation Speed is speed of emulator.
#
# Possible values are:
#   0  - lowest speed, till
#   40 - fastest
#
# Default is 10 (normal speed - 1 MHz)

        Emulation Speed = 10

#########################################################################
# Enhance Disk Speed says if the disk spinning should be equal to the
# host machine instead of as in real Apple][ computer.
#
# Possible values are:
#   0 - yes, the disk spinning speed is like in real Apple][
#       1 - use enhanced disk speed
#
# Default is 1.

        Enhance Disk Speed = 1

########################################################################
# Video Emulation:
# Please, remember that you always can change it using F9 key in
# emulator.
#
# Possible values are:
#       0       - use monochrome screen with given color as white (see below
#         Monochrome Color section)
#
# Color modes, which names speak for themselves.
#       1       - Color Standard
#       2       - Color Text Optimized
#       3       - Color TV emulation
#       4       - Color Half-Shift
#
# Monochrome modes with predefined monochrome colors
#       5       - Monochrome Amber
#       6       - Monochrome Green
#       7       - Monochrome White
#
# Default is 1.

        Video Emulation = 1

########################################################################
# Monochrome Color:
# Define monochrome color that suit you best here. Color is defined as
# #RRGGBB, where RR is 2 digits for Red color intensity, GG is the same
# for Green color, and BB for Blue. All digits are in HEX-format, 0-9
# and A-F.
#
# Default is #C0C0C0.

        Monochrome Color = #C0C0C0

########################################################################
# Singlethreaded:
# By default, a large share of the emulator's drawing code processing is
# performed on a separate thread, probably in a different core.
# Singlethreaded forces the old behavior.
#
# Possible values are:
#   0 - Turn off for most modern notebook or desktop computers.
#   1 - Turn on for low-resource lightweight platforms.
#
# Default is 0.

    Singlethreaded = 0

########################################################################
# Mouse in slot 4. Yes, old Apples][ have it! First they saw it in Xerox
# Development Center.
#
# Possible values are:
#   0 - off
#   1 - on
#
# Remember that you can not use Mouse and Mockingboard/Phasor at the
# same time, because they use the same slot (#4). So, before enabling
# mouse support in your machine, switch off Mockingboard (see section
# above).
#
# Default is 0.

        Mouse in slot 4 = 0

########################################################################
# Parallel printer:
# Parallel printer allows you to print any DOS3.3 or Applesoft Basic(tm)
# output to specified file (after PR#1 at DOS3.3 prompt).
#
# Default is Printer.txt in working directory (which is set inside
# linapple bin).

        Parallel Printer Filename =

# Printer timeout allows you to set the timeout in seconds after which
# the printer file is closed when no more printing activity is detected.
#
# Default is 10 seconds.

        Printer idle limit = 10
# Append to printer file:
#
# Possible values are:
#   0 - overwrite an existing printer file
#   1 - always append to an existing printer file
#
# Default is 1.

        Append to printer file = 1

########################################################################
# HDD - Hard Disk Device for Apple][
#
# Possible values are:
#   0 - no Harddisk support
#   1 - yes, give that Harddisk!
#
# Remember that hard disk images for Apple][ are in .HDV format as a
# rule (with .hdv extensions). Hard disk uses Slot 7 in Apple][. So, to
# access it use something like '] PR#7' at Applesoft Basic(tm) prompt.
#
# Default is 0.

        Harddisk Enable = 1

# A ProDOS-compatible clock card
# To enable, give the slot# for which the card is to be inserted
# To disable, say "0" here.  (This card won't work in slot 0.)
#
# Default is 4.

        Clock Enable = 4

# HDV Starting Directory is the starting directory for choose HDV disk
# images.
#
# Default is your home directory (if not set).

        HDV Starting Directory = /roms/apple2

# And you may also predefine hard disk images here, for 1 and 2
# correspondingly. Please, use Shift+F3 and Shift+F4 in emulator for
# change them in real time. Remember that values given here will be
# rewritten if you change them in emulator.
#
# Default is no HDV images.

        Harddisk Image 1 = {{HDD1}}
        Harddisk Image 2 = {{HDD2}}

########################################################################
# Slot 6 Directory:
# Starting directory for chosing Apple's disk images in slot 6 (usual
# slot for FDD 140Kb Apple's disks).
#
# Default is your home directory (if not set).

        Slot 6 Directory =

# You may also provide images to be inserted in 1 and 2 drive (D1 or D2)
# of Slot 6 at startup.
#
# Default is none. Starting with image named Master.dsk in current
# directory.
#
# To get access to the disk in second drive (D2), use something like
# '] CATALOG,D2' at Applesoft DOS(tm) prompt.

        Disk Image 1 =
        Disk Image 2 =

# The next parameter defines if you wish to auto-load these disk images
# in drives at startup!
#
# Default is 0 (Off), suggested: 1 (On).

        Slot 6 Autoload = 0

########################################################################
# Save State Filename
# File name for saving/loading state with keys F11 and F12 in emulator.
# You can choose it at runtime by pressing F11 (for saving) or F12 (for
# loading).
#
# Default is none.

        Save State Filename =

# SaveSate Directory is a directory where current states will be saved
# by using F11, F12 (or ALT+F11, ALT+F12 keys, or Ctrl+0..9,
# Ctrl+Shift+0..9).
#
# Default is none, which means your home directory.

        Save State Directory =

# Define if you wish to save state on exit and restore it at startup by
# the next parameter. Possible values are:
#   0 - off
#   1 - on
# When On, save state will be saved in Save State Filename at exit, and
# will be restored at startup.
#
# Default is 0.

        Save State On Exit = 0

########################################################################
# Functions at startup:
#
# Fullscreen mode:
#   0 - no (default)
#   1 - yes

        Fullscreen = 0

# Boot at Startup: if emulator should boot after starting up from Disk1
# in SLot 6. Booting at startup disables show logo.
#   0 - no (default)
#   1 - yes

        Boot at Startup = 0

# Show Leds while accessing disks (140Kb and HDD) or not.
#   0 - no
#   1 - yes (default)

        Show Leds = 1

########################################################################
# FTP Server - full path to default FTP server with Apple2 disk images
# FTP UserPass - user:password for accessing this server
# FTP Local Dir - path on local disk to store downloaded ftp files

# WARNING: FTP Local Dir should be existing directory with write access
#          either FTP won't work.
#
# NOTE: FTP Server MUST end with '/' sign either it won't work!
#       FTP Local Dir should not end with '/'.
#
# NOTE: Also there must be cache directory (e.g. directory named "cache"
#       inside FTP Local Dir where all downloaded directories are cached
#       for 3 days.

        FTP Server    = ftp://ftp.apple.asimov.net/pub/apple_II/images/games/
        FTP ServerHDD = ftp://ftp.apple.asimov.net/pub/apple_II/images/
        FTP UserPass  = anonymous:my-mail@mail.com
        FTP Local Dir =

########################################################################
# Screen properties
# Not all screen sizes can work in full screen mode, so be careful. Also
# if you are using not default mode, the speed of emulator can fall,
# which can be spotted on old machines.
#
# Screen factor is a zooming screen. Values less than 1.0 will make
# screen smaller and vice versa! Suggested values are 0.3 till 3.0.
#
# Default is 1.0 (560 x 384).

        Screen factor = 1.0

# If you want to enter Screen Width and Height directly, comment option
# "Screen factor" above (add # in front of it), and uncomment "Screen
# Width" and "Screen Height" below. For best results, use a height
# divisible by 192 to avoid more artefacts when using scanline video
# effects.

#       Screen Width  = 560

```

### Startup Script 
/usr/local/bin/apple2.sh

```
#!/bin/bash

##################################################################
# Apple II script by Slayer366.  Much of this script takes from  #
# the great work from other launch scripts by Christian Haitian  #
# and EnsignRutherford.  It has then been revised for Apple II.  #
##################################################################

sudo chmod 666 /dev/tty0 2>/dev/null
sudo chmod 666 /dev/tty1 2>/dev/null
sudo chmod 666 /dev/uinput 2>/dev/null

EMULATOR=$1
if [ "$#" -gt 2 ]; then
  GAME="$3"
else
  GAME="$2"
fi

if [[ $EMULATOR == "linapple" ]]; then
  directory=$(dirname "$GAME" | cut -d "/" -f2)
  GPTOKEYB="/opt/inttools/gptokeyb -1"
  export SDL_GAMECONTROLLERCONFIG_FILE="/opt/linapple/gamecontrollerdb.txt"
  export SDL_GAMECONTROLLERCONFIG="$(cat /opt/linapple/gamecontrollerdb.txt 2>/dev/null)"

  # Safe game name for custom files
  GAMENAME=$(basename "${GAME%.*}")
  GAMENAME_SAFE=$(printf '%q' "$GAMENAME")

  custom_gamecontrols_nocase=$(find "/$directory/apple2/controls/" -maxdepth 1 -iname "${GAMENAME_SAFE}.gptk" 2>/dev/null | head -n1)

  custom_linappleconfig_nocase=$(find "/$directory/apple2/conf/" -maxdepth 1 -iname "${GAMENAME_SAFE}.conf" 2>/dev/null | head -n1)

  # Hotkey for Chi/GameForce
  if grep -q "190000004b4800000010000001010000" /etc/emulationstation/es_input.cfg 2>/dev/null || [[ -e "/dev/input/by-path/platform-gameforce-gamepad-event-joystick" ]]; then
    export HOTKEY="l3"
  fi

  # Load controls
  if [ -f "$custom_gamecontrols_nocase" ]; then
    echo "Loading custom .gptk: $custom_gamecontrols_nocase" >> /dev/tty1
    $GPTOKEYB "linapple" -c "$custom_gamecontrols_nocase" &
  else
    $GPTOKEYB "linapple" -c "/opt/linapple/controls/linapple.gptk" &
  fi

  if [[ "${GAME##*.}" =~ ^[sS][hH]$ ]]; then
    bash "$GAME"
  elif [[ "${GAME##*.}" =~ ^[aA][pP][pP][lL][eE]2$ ]]; then
    DISK1=""; DISK2=""; CONF=""; PARAMS=""; APPLE2_BASE_DIR="/$directory/apple2/"
    dos2unix "$GAME" 2>/dev/null
    while IFS='=' read -r key value; do
      key=$(echo "$key" | xargs); value=$(echo "$value" | xargs)
      case "$key" in
        DISK1) DISK1="${APPLE2_BASE_DIR}${value}" ;;
        DISK2) DISK2="${APPLE2_BASE_DIR}${value}" ;;
        CONF) CONF="${APPLE2_BASE_DIR}conf/${value}" ;;
      esac
    done < "$GAME"

    [ -n "$DISK1" ] && PARAMS+=" --d1 \"$DISK1\""
    [ -n "$DISK2" ] && PARAMS+=" --d2 \"$DISK2\""
    [ -n "$CONF" ] && PARAMS+=" --conf \"$CONF\""

    if [ -z "$CONF" ] && [ -f "/boot/rk3326-rg351v-linux.dtb" ]; then
      PARAMS+=" --conf /opt/linapple/conf/invertedjoy.conf"
    fi

    LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple ${PARAMS} --autoboot
  else
    BASE_CONF="/opt/linapple/conf/normaljoy.conf"
    HDD_TEMPLATE="/opt/linapple/conf/hddtemplate.conf"

    if [[ "${GAME,,}" == *.hdv ]]; then
      TMP_CONF="/tmp/linapple_hdd_$(basename "${GAME%.*}" | tr ' ' '_').conf"

      cp -f "${HDD_TEMPLATE:-$BASE_CONF}" "$TMP_CONF" 2>/dev/null || cp -f "$BASE_CONF" "$TMP_CONF"

      # Replace placeholders
      ESCAPED_GAME=$(echo "$GAME" | sed 's/[\/&]/\\&/g')
      sed -i "s/{{HDD1}}/$ESCAPED_GAME/g" "$TMP_CONF"
      sed -i "s/{{HDD2}}//g" "$TMP_CONF"

      # Ensure enable
      grep -q "^[[:space:]]*Harddisk Enable[[:space:]]*=[[:space:]]*1" "$TMP_CONF" || echo "        Harddisk Enable = 1" >> "$TMP_CONF"

      echo "→ HDD config: $TMP_CONF" >> /dev/tty1
      grep "Harddisk Image 1" "$TMP_CONF" >> /dev/tty1

      LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple --conf "$TMP_CONF" --autoboot

      rm -f "$TMP_CONF" 2>/dev/null
    elif [ -f "$custom_linappleconfig_nocase" ]; then
      LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple --conf "$custom_linappleconfig_nocase" --d1 "$GAME" --autoboot
    elif [ -f "/boot/rk3326-rg351v-linux.dtb" ]; then
      LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple --conf "/opt/linapple/conf/invertedjoy.conf" --d1 "$GAME" --autoboot
    elif [ -f "/boot/rk3326-gameforce-linux.dtb" ]; then
      LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple --conf "/opt/linapple/conf/chijoy.conf" --d1 "$GAME" --autoboot
    else
      LD_LIBRARY_PATH=/opt/linapple/libs /opt/linapple/linapple --conf "/opt/linapple/conf/normaljoy.conf" --d1 "$GAME" --autoboot
    fi
  fi

  unset SDL_GAMECONTROLLERCONFIG_FILE SDL_GAMECONTROLLERCONFIG
  pkill -9 -x gptokeyb 2>/dev/null
  printf "\033c" > /dev/tty0 2>/dev/null
  printf "\033c" > /dev/tty1 2>/dev/null
  sudo systemctl restart oga_events 2>/dev/null &

elif [[ $EMULATOR == "applewin" ]]; then
  sudo chown ark:ark /home/ark/.applewin/applewin.conf
  sed -i 's/Last Harddisk Image 1=.*/Last Harddisk Image 1=/' ~/.applewin/applewin.conf
  if [[ "$2" == *"no-"* ]]; then
    sudo sed -i 's/Video Style\=.*/Video Style\=0/g' /home/ark/.applewin/applewin.conf
  else
    sudo sed -i 's/Video Style\=.*/Video Style\=1/g' /home/ark/.applewin/applewin.conf
  fi
  sudo chown ark:ark /home/ark/.applewin/applewin.conf
  directory=$(dirname "$GAME" | cut -d "/" -f2)
  GPTOKEYB="/opt/inttools/gptokeyb -1"
  export SDL_GAMECONTROLLERCONFIG_FILE="/opt/linapple/gamecontrollerdb.txt"
  export SDL_GAMECONTROLLERCONFIG="$(cat /opt/linapple/gamecontrollerdb.txt)"

  gamecontrols=$(basename "${GAME%.*}")
  custom_gamecontrols_nocase=$(find "/$directory/apple2/controls" -maxdepth 1 -iname "${gamecontrols}.gptk" | head -n1)

  if grep -q "190000004b4800000010000001010000" /etc/emulationstation/es_input.cfg 2>/dev/null || \
     [ -e "/dev/input/by-path/platform-gameforce-gamepad-event-joystick" ]; then
    export HOTKEY="l3"
  fi

  if [ -f "$custom_gamecontrols_nocase" ]; then
    $GPTOKEYB "sa2" -c "$custom_gamecontrols_nocase" &
  else
    $GPTOKEYB "sa2" -c "/opt/linapple/controls/linapple.gptk" &
  fi

  if [ ".${GAME##*.}" = ".sh" ] || [ ".${GAME##*.}" = ".SH" ]; then
    "$GAME"
  elif [ ".${GAME##*.}" = ".apple2" ] || [ ".${GAME##*.}" = ".APPLE2" ]; then
    DISK1=""; DISK2=""; PARAMS=""; APPLE2_BASE_DIR="/$directory/apple2/"
    dos2unix "${GAME}" 2>/dev/null
    while IFS='=' read -r key value; do
      key=$(echo "$key" | xargs)
      value=$(echo "$value" | xargs)
      case "$key" in
        DISK1) DISK1="${APPLE2_BASE_DIR}${value}" ;;
        DISK2) DISK2="${APPLE2_BASE_DIR}${value}" ;;
        CONF)  CONF="${APPLE2_BASE_DIR}conf/${value}" ;;
      esac
    done < "${GAME}"
    [ -n "$DISK1" ] && PARAMS+=" -1 ${DISK1}"
    [ -n "$DISK2" ] && PARAMS+=" -2 ${DISK2}"
    [ -n "$CONF" ]  && PARAMS+=" --conf ${CONF}"
    LD_LIBRARY_PATH=/opt/applewin/libs /opt/applewin/applewin/sa2 --game-mapping-file /opt/linapple/gamecontrollerdb.txt --fixed-speed --no-imgui ${PARAMS}
  elif [ ".${GAME##*.}" = ".hdv" ] || [ ".${GAME##*.}" = ".HDV" ]; then
    LD_LIBRARY_PATH=/opt/applewin/libs /opt/applewin/applewin/sa2 --game-mapping-file /opt/linapple/gamecontrollerdb.txt --fixed-speed --no-imgui --h1 "$GAME"
    sed -i 's/Last Harddisk Image 1=.*/Last Harddisk Image 1=/' ~/.applewin/applewin.conf
  else
    LD_LIBRARY_PATH=/opt/applewin/libs /opt/applewin/applewin/sa2 --game-mapping-file /opt/linapple/gamecontrollerdb.txt --fixed-speed --no-imgui -1 "$GAME"
  fi
  unset SDL_GAMECONTROLLERCONFIG_FILE
  unset SDL_GAMECONTROLLERCONFIG
  if [[ ! -z $(pidof gptokeyb) ]]; then
    sudo kill -9 $(pidof gptokeyb) 2>/dev/null
  fi
  printf "\033c" >> /dev/tty0
  printf "\033c" >> /dev/tty1
  sudo systemctl restart oga_events & 2>/dev/null

elif [[ $EMULATOR == "shamusworld" ]]; then
  directory=$(dirname "$GAME" | cut -d "/" -f2)
  GPTOKEYB="/opt/shamusworld/gptokeyb -1"
  export SDL_GAMECONTROLLERCONFIG_FILE="/opt/shamusworld/gamecontrollerdb.txt"
  export SDL_GAMECONTROLLERCONFIG="$(cat /opt/shamusworld/gamecontrollerdb.txt)"

  gamecontrols=$(basename "${GAME%.*}")
  custom_gamecontrols_nocase=$(find "/$directory/apple2/controls" -maxdepth 1 -iname "${gamecontrols}.gptk" | head -n1)

  if [ -f "$custom_gamecontrols_nocase" ]; then
    $GPTOKEYB "apple2" -c "$custom_gamecontrols_nocase" &
  else
    $GPTOKEYB "apple2" -c "/opt/shamusworld/controls/apple2.gptk" &
  fi

  if [ ".${2##*.}" = ".sh" ] || [ ".${2##*.}" = ".SH" ]; then
    "$2"
  elif [ ".${2##*.}" = ".apple2" ] || [ ".${2##*.}" = ".APPLE2" ]; then
    DISK1=""; PARAMS=""; APPLE2_BASE_DIR="/$directory/apple2/"
    dos2unix "${2}" 2>/dev/null
    while IFS='=' read -r key value; do
      if [ "$key" == "DISK1" ]; then DISK1+=" ${APPLE2_BASE_DIR}${value}"; fi
    done < "${2}"
    [ -n "$DISK1" ] && PARAMS+=" ${DISK1}"
    cd /opt/shamusworld
    /opt/shamusworld/apple2 ${PARAMS}
  else
    cd /opt/shamusworld
    /opt/shamusworld/apple2 "$2"
  fi
  unset SDL_GAMECONTROLLERCONFIG_FILE
  unset SDL_GAMECONTROLLERCONFIG
  if [[ ! -z $(pidof gptokeyb) ]]; then
    sudo kill -9 $(pidof gptokeyb) 2>/dev/null
  fi
  printf "\033c" >> /dev/tty0
  printf "\033c" >> /dev/tty1
  sudo systemctl restart oga_events & 2>/dev/null

elif [[ $EMULATOR == "retroarch" ]] && [[ $2 == "mess" ]]; then
  if [ ".${GAME##*.}" = ".hdv" ] || [ ".${GAME##*.}" = ".HDV" ]; then
    msgbox "This hard drive image will not work with the $EMULATOR mess emulator.  Please change the emulator for this game to applewin then try it again."
    exit 0
  fi
  directory=$(dirname "$GAME" | cut -d "/" -f2)
  /usr/local/bin/"$EMULATOR" -v -L /home/ark/.config/"$EMULATOR"/cores/"$2"_libretro.so "apple2e -rp /$directory/bios -gameio joy -flop1 \"$3\""
else
  if [ ".${GAME##*.}" = ".hdv" ] || [ ".${GAME##*.}" = ".HDV" ]; then
    msgbox "This hard drive image will not work with the $EMULATOR emulator.  Please change the emulator for this game to applewin then try it again."
    exit 0
  fi
  LD_LIBRARY_PATH=/opt/applewin/libs/ /usr/local/bin/"$EMULATOR" -L /home/ark/.config/"$EMULATOR"/cores/"$2"_libretro.so "$3"
fi
```