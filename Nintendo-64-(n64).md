Testing

### In-Game Button Mappings
These are defined in the **[Input-SDL-Control1]** to **[Input-SDL-Control4]** sections (only **Control1** is active; others are disabled/unplugged).  
They map your gamepad buttons/axes to **N64 controller inputs**.

#### Player 1 ([Input-SDL-Control1]) - Active Controller
| Config Line | Value | N64 Input | Notes/Likely Gamepad |
|-------------|-------|-----------|----------------------|
| DPad R | `"button(17)"` | D-Pad Right | DPad Right |
| DPad L | `"button(16)"` | D-Pad Left | DPad Left |
| DPad D | `"button(15)"` | D-Pad Down | DPad Down |
| DPad U | `"button(14)"` | D-Pad Up | DPad Up |
| Start | `"button(9)"` | Start | Start/Menu |
| Z Trig | `"button(3)"` | Z Trigger | Y/Triangle? |
| B Button | `"button(0)"` | B | B/Circle |
| A Button | `"button(1)"` | A | A/Cross |
| **C Button R** | `"axis(2+)"` | **C Right** | **Right Analog X+** |
| **C Button L** | `"axis(2-)"` | **C Left** | **Right Analog X-** |
| **C Button D** | `"axis(3-)"` | **C Down** | **Right Analog Y-** |
| **C Button U** | `"axis(3+)"` | **C Up** | **Right Analog Y+** |
| R Trig | `button(4)` | R Trigger | R1 |
| L Trig | `button(5)` | L Trigger | L1 |
| **X Axis** | `"button(16,17)axis(0-,0+)"` | **Analog Stick Left/Right** | DPad L/R + **Left Analog X** |
| **Y Axis** | `"button(14,15)axis(1-,1+)"` | **Analog Stick Up/Down** | DPad U/D + **Left Analog Y** |

- **plugin = 2** → Mem Pak enabled.
- **AnalogDeadzone = "4096,4096"** / **AnalogPeak = "32768,32768"** → Standard deadzone/peak for sticks.
- **MouseSensitivity = "2.00,2.00"** → Unused (mouse=False).

#### Players 2-4 ([Input-SDL-Control2/3/4]) - Inactive
All empty/unplugged (`plugged = False`, `device = -1`):
```
DPad R/L/D/U = ""
Start = ""
Z Trig = ""
B Button = ""
A Button = ""
C Button R/L/D/U = ""
R Trig = ""
L Trig = ""
X Axis = ""
Y Axis = ""
```
To enable: Set `plugged = True`, `device = 1` (for P2), `name = "play_joystick"`, copy mappings.

### Hotkey Mappings ([CoreEvents])
These are **global hotkeys** for pause/menu, save/load, etc.  
- **Kbd Mapping**: Keyboard keys (SDL keysym numbers).
- **Joy Mapping**: Gamepad combos (`"J0B<m>/B<n>"` = hold Bm + press Bn on Joystick 0).

#### Keyboard Hotkeys (Kbd Mapping)
| Action | Keysym Code | Key Name |
|--------|-------------|----------|
| Stop | 27 | Escape |
| Fullscreen | 0 | (None) |
| **Save State** | 286 | F5 |
| **Load State** | 288 | F7 |
| Increment Slot | 0 | (None) |
| **Reset** | 290 | F9 |
| Speed Down | 291 | F10 |
| Speed Up | 292 | F11 |
| **Screenshot** | 293 | F12 |
| **Pause** | 112 | P |
| Mute | 109 | M |
| Increase Volume | 93 | ] |
| Decrease Volume | 91 | [ |
| **Fast Forward** | 102 | F |
| Frame Advance | 47 | / |
| Gameshark | 103 | G |
| Slot 0-9 | 48-57 | 0-9 |
| Speed Limiter Toggle | 121 | Y |

#### Gamepad Hotkeys (Joy Mapping) - Current Combos (All use J0B12 as modifier)
| Action | Value | Breakdown |
|--------|-------|-----------|
| **Pause/Menu** | `"J0B12/B1"` | **Hold button(12) + A** |
| **Save State** | `"J0B12/B5"` | **Hold button(12) + L1** |
| **Load State** | `"J0B12/B4"` | **Hold button(12) + R1** |
| Stop/Exit | `"J0B12/B13"` | **Hold button(12) + button(13)** (power?) |
| Others (Empty) | `""` | Reset, Speed Down/Up, Screenshot, Mute, Vol +/-, Fast Forward, Frame Advance, Gameshark, Increment Slot, Fullscreen |

- **button(12)** = Likely Select/FN/L3 (ideal modifier—no N64 conflict).

### Button/Axis Reference Table (Your Gamepad)
For editing: SDL button numbers from config.

| SDL ID | Type | Mapped To | Likely Label |
|--------|------|-----------|--------------|
| button(0) | Button | B | B |
| button(1) | Button | A | A |
| button(3) | Button | Z Trig | Y |
| button(4) | Button | R Trig | R1 |
| button(5) | Button | L Trig | L1 |
| button(9) | Button | Start | Start |
| button(12) | Button | (Unused) | **Select/FN** |
| button(13) | Button | (Power?) | Power |
| button(14-17) | Buttons | DPad U/D/L/R | DPad |
| **axis(0)** | **Axis** | **X Stick (Left Analog LR)** | Left Stick X |
| **axis(1)** | **Axis** | **Y Stick (Left Analog UD)** | Left Stick Y |
| **axis(2)** | **Axis** | **C Buttons (Right Analog LR)** | Right Stick X |
| **axis(3)** | **Axis** | **C Buttons (Right Analog UD)** | Right Stick Y |

**To Edit**: Open `/home/ark/.config/mupen64plus/mupen64plus.cfg`, modify lines directly. Test in-game. For permanence: `/roms/n64/controls/Default.ini`.