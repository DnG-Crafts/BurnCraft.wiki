# Troubleshooting and FAQ

## Starting BurnCraft

**BurnCraft won't start, or closes straight away.** It shows a message saying what went wrong, and saves the details to `crash.log` in BurnCraft's data folder: `%APPDATA%\BurnCraft\data` on Windows, `~/Library/Application Support/BurnCraft` on macOS, `~/.local/share/burncraft` on Linux. Include that file if you report the problem.

**Nothing appears at all.** BurnCraft writes `startup.log` in the same folder each time it starts, showing how far it got. If the last line says the window is open, BurnCraft is running somewhere you can't see it: check the taskbar. It now opens in the default position if the saved one is off screen. If BurnCraft is already running, it tells you rather than opening a second copy. If the graphics driver crashes while BurnCraft is opening, it says so, and uses OpenGL from the next start on (delete the file `use-opengl` in the same folder to try the faster renderer again).

**"BurnCraft couldn't start its graphics."** BurnCraft draws with DirectX 12 or Vulkan, and falls back to OpenGL automatically. Update your graphics driver from the maker of your graphics chip (Intel, AMD or NVIDIA) rather than relying on Windows Update. On very old PCs, virtual machines or over remote desktop, you can make it use OpenGL straight away by setting the environment variable `BURNCRAFT_RENDERER` to `gl`.

**Does it need anything installed?** No. On Windows, `burncraft.exe` runs on its own on 64-bit Windows 10 or 11; copy it anywhere and run it. Settings are kept in the data folder above.

## Connecting

**My Ruida laser won't connect over Ethernet.**
- Check the IP address in Devices matches the one on the machine's panel (network settings).
- Your computer must be on the same network range (for example 192.168.1.x). If the laser is plugged straight into the computer, give the computer's network adapter a fixed address in the same range.
- Allow BurnCraft through the Windows firewall on private networks.
- Only one program can talk to the controller at a time - close other laser software.

**My G-code laser won't connect.**
- Pick the right **serial port** (unplug and replug the laser to see which one appears) and **baud rate**. Ports are called `COM3` and so on on Windows, `/dev/cu.usbmodem…` or `/dev/cu.usbserial…` on macOS, and `/dev/ttyACM0` or `/dev/ttyUSB0` on Linux.
- **Linux:** if Find My Laser says it has no permission to open the port, run `sudo usermod -aG dialout $USER` and restart the computer. In a virtual machine, pass the laser's USB device through to it.
- Try turning **Raise DTR when connecting** on or off.
- If it connects but won't move, it may be locked by an alarm: click **Unlock ($X)** in the Move tab, or home it.

**Home says the controller can't home (GRBL error 5).** Homing is turned off in the controller (setting `$22` is 0), usually because the machine has no limit switches - common on small diode lasers. Jog the head to the origin corner, or move it there by hand with the laser off, before starting a job. If your machine does have limit switches, send `$22=1` in the **Console** tab to turn homing on.

## Burning

**Nothing happens on one layer.** Check the layer's **Output** box is ticked, and that the shapes are closed if the layer is set to Fill (open shapes can't be filled). The Preview lists layers that were skipped and why.

**Text is filled with lines or comes out as outlines when I wanted solid letters.** Set the layer to **Fill**. For single strokes instead, use the **BurnCraft Single Line** font.

**Overlapping letters cut through each other.** Select the text and tick **Welded** in the edit bar.

**Engraving edges look ragged or doubled.** Turn on **Overscanning**, or turn off **Bi-directional**. Check your machine's belts and scan offset settings.

**Parts are slightly too small / joints are loose.** That's the kerf. Measure it with the **Kerf** test pattern, then use **Kerf Offset** in the cut settings, or the kerf setting in the Box maker and Inlay tool.

**Parts fall through the honeycomb.** Add **Tabs** in the cut settings.

**The photo looks dark and muddy.** Raise contrast and brightness, try a lighter **gamma**, use **Atkinson** dithering, and check with **Burn Preview** and the Realistic preview. A coarser interval often looks better on wood.

**The job is in the wrong place.** Check the **Origin** corner in Devices matches your machine, and **Frame** before starting.

## Designing

**A shape keeps jumping back when I move it.** It has a constraint. Open **Arrange → Parameters & Constraints** to change or switch it off, and turn on **View → Show Constraints** to see them.

**Everything I draw appears several times.** **View → Symmetry** is on - set it to Off.

**I can't move a shape.** It may be locked (**Edit → Unlock**) or on a hidden layer.

**Imported shapes are cut twice.** The file has shapes on top of each other: use **Edit → Delete Duplicates**, or **Laser → Check Design**, which also finds shapes that share an edge.

## Files

**BurnCraft crashed - is my work lost?** Probably not. Start BurnCraft again and it will offer to restore your last auto-saved version.

**Can I open my LightBurn projects?** Yes - `.lbrn2` and `.lbrn` files open with their layers, settings, shapes, pictures and text. BurnCraft saves in its own `.bcproj` format.

**Can I open my RDWorks projects?** Yes - `.rld` files saved by RDWorks V8 open with their layers, speeds and powers, shapes, text (as outlines), pictures and groups. If one won't open, it may be from another RDWorks version: please send the file in an issue so support can be added.

**Can I open my LaserPecker Design Space projects?** Yes - `.lp2` files open with their shapes, editable text, pictures, groups, hidden objects and layer settings.

**PDF/AI import is missing text.** Text inside PDFs isn't imported. In the program you exported from, convert text to outlines (paths) first.

## Still stuck?

Open an issue on the project's GitHub page with what you tried, your machine and controller, and a screenshot.
