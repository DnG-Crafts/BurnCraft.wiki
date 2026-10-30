# Machines and Devices

Open **Devices** from the top toolbar or the Laser panel. You can keep any number of machines; each remembers its own settings. The window lists them with their controller and connection underneath each name; click one to make it the active machine (or pick it from the list in the Laser panel). Below the list is a short summary of the selected machine: how it connects, its work area and its origin corner. Machines can only be switched while disconnected.

- **Find My Laser** - looks at every USB serial port for a laser and lists what it finds: GRBL (including grblHAL and FluidNC), Marlin, Smoothieware, the LaserPecker 2, and Ruida controllers connected by USB. It tries the common baud rates (115200, 460800, 250000, 921600, 57600) by itself. Select a result and click **Add Machine**. The port of a machine that's already connected is skipped. Network (Ethernet) controllers can't be found this way: use **Create Manually**.
- **Create Manually** - a step-by-step wizard: pick the controller (GRBL, GRBL-M3, Marlin, Smoothieware, Custom G-code, Ruida, Galvo or LaserPecker 2), how it's connected (Ruida: Ethernet or USB), the IP address or serial port (a Ruida on Ethernet can be checked with **Check connection**), the name and work area (lens size for galvos), whether speeds are shown per second or per minute, and the origin corner. The last step shows a summary; **Finish** adds the machine.
- **Edit** - shows every setting of the selected machine below the list (double-clicking a machine does the same); **Done Editing** hides them again. **Duplicate** adds a copy, **Remove** deletes it.
- **Import…** - add machines from a file:
  - a **BurnCraft device file** (`.bcdev`), exported from BurnCraft on this or another computer;
  - a **LightBurn device file** (`.lbdev` or `.lbzip`, as supplied by some laser makers, e.g. LaserPecker). The work area, origin, baud rate, port, full-power S value, start/end G-code, air assist, DTR, home-on-connect and macros carry over. A network (Ethernet) controller's IP address comes across when the file has one; if not, BurnCraft asks you to enter it under Connection. For USB machines, pick the port in Devices.
- **Export…** - save the selected machine to a `.bcdev` file, with every setting. **Export All…** saves the whole list in one file, handy as a backup or when setting up a new computer.

## Controllers

### Ruida (DSP) - most CO2 lasers

- **Connection:** **Ethernet** (enter the controller's **IP address**, shown on the machine's panel under network settings) or **USB**.
- Set the **work area** and **origin** corner to match your machine.
- Ruida controllers handle acceleration and corner power themselves; min/max power in the layer settings control the power at corners.

### G-code - diode lasers and hobby machines

For GRBL, Marlin, Smoothieware and similar boards over USB serial.

- **Serial port** and **baud rate** (GRBL is usually 115200; some machines, such as the LaserPecker LP2, use other speeds - check the maker's file or manual).
- **Full-power S value** - GRBL `$30` (usually 1000), Marlin 255, Smoothieware 1.
- **Home when connecting**, **Raise DTR when connecting** (resets Arduino-based boards; some machines need this off), **Air assist uses M7** instead of M8.
- **Start / end G-code** - added to every job (for example to turn on a fan or move to a park position).
- **Macros** - one-click buttons in the Laser panel that send your own G-code (for example a LaserPecker's red dot or electric stand commands).
- The **Console** tab lets you type commands and see replies; **Unlock ($X)** in the Move tab clears a GRBL alarm.

#### Machine Settings (GRBL)

GRBL keeps its own configuration in the controller: steps per mm, speeds, acceleration, travel, homing, laser mode and so on (the `$$` settings). Open **Laser → Machine Settings (GRBL)…**, or **Machine Settings…** in the Console tab.

- When connected, the settings are read from the controller and listed with their names; hover over a name to see what it does. **Read from Controller** reads them again.
- Change values in the table: switches are tick boxes, axis settings (such as direction invert) have X / Y / Z boxes. Changed settings are highlighted, and values that don't fit a setting are shown in red.
- **Write Changes** sends only the settings you changed, after asking you to confirm, then reads them all back. **Undo Changes** puts back the controller's values.
- **Export…** saves the settings to a text file (`$N=value` lines). Do this before changing anything, so you can go back. **Import…** loads a settings file into the table; check it, then **Write Changes**.
- **Unlock ($X)** clears an alarm.
- If the controller's `$30` (full power) differs from this machine's **Full-power S value**, the window says so; **Use $30** fixes it.

### Galvo - fiber and UV markers (BJJCZ / EZCad2 boards)

- **Lens field size** - the marking area of your lens.
- **Laser source**, **MOPA pulse width** (MOPA sources), and **Orientation** (flip X/Y, swap X/Y) so the result isn't mirrored.
- Timing: **Travel speed**, **Framing (red light) speed**, **laser on/off delays**, **polygon delay**, **jump delays**. Start with the defaults and adjust if lines have dots at the ends or gaps at corners.
- Per-layer **Frequency** sets the pulse frequency.

### LaserPecker 2

The LP2 has its own USB protocol rather than G-code (other LaserPecker models, such as the LP2 Plus, use GRBL and a device file). It shows up as a CH340 serial port; on Windows install the CH340 driver, and close the LaserPecker app first.

- **Serial port** - the only connection setting. The baud rate is fixed (460800).
- **Marking field** - fixed at 100 × 100 mm, measured from the top-left.
- **Depth** - layer speeds are shown and typed as depth (1-100 %), as in the LaserPecker app: deeper is slower. Power is the layer's max power.
- **Frame** traces the job's outline with the preview light for 15 seconds, or until **Stop**.
- Line layers go to the machine as G-code; **Fill** and **Image** layers as a bitmap with 0.1 mm pixels (a Fill + Line layer goes as G-code). The LP2 takes one file at a time, so a job of several layers, or several passes of an engraving, is sent part by part, each when the one before has finished.
- It can't pause from BurnCraft and has no head to jog or home. **Stop** ends a preview; if a job keeps going after **Stop**, press the button on the machine.

## Work area and origin

- **Work area** - the bed size in mm. The design area shows exactly this size.
- **Origin** - which corner the machine homes to. BurnCraft converts positions so a design in the top-left of the screen is burned in the top-left of the bed.
- **Rapid speed** - how fast the head moves between cuts (used for time estimates).
- **Speed units** - show speeds per second (mm/s, usual for CO2 and galvo lasers) or per minute (mm/min, usual for diode lasers, whose G-code feed rates are per minute). It's per machine and only changes how speeds are shown and typed: layer speeds, material tests, the Move tab and the material library. Switching doesn't change any job (300 mm/s simply shows as 18000 mm/min). Inches or millimetres is set under **View** for the whole app, giving in/s or in/min. New G-code machines start in mm/min; Ruida and galvo machines in mm/s.

## Settings that apply everywhere

The **Settings** window (gear icon) has units, Y direction, grid, snapping, theme and remote monitoring - see [The Workspace](The-Workspace#settings).
