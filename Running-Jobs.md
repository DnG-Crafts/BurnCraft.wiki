# Running Jobs

## Where the job goes

The design area is your bed at true size: a shape placed in a corner of the design area is burned in that corner of the bed. Place your design where your material is. Use the **Position laser** tool or the **Move** tab to find where the material is, or the [[Camera]] overlay to see it.

## The Laser panel

| Control | Use |
| --- | --- |
| Status line | *Ready* and the machine's name when connected; a progress bar while a job is sent or running. |
| **Pause / Resume**, **Stop** | Control a running job. |
| **Start** | Sends and starts the job (asks to confirm first). |
| **Frame** | The head traces the job's outline with the laser **off**, so you can check it's on the material. |
| **Frame (laser on)** | Traces the outline at very low power, set by **Frame power** (machines that support it). Galvos frame with their red pointer. |
| **Home** / **Go to Origin** | Home the machine, or move the head to its origin. |
| **Cut Selected Graphics** | Only send the selected shapes - handy for re-cutting one part or running one tile. |
| **Rotary** | Wrap jobs around a roller or chuck; see [[Rotary]]. |
| **Preview** | See exactly what will happen (also `Alt+P`). |
| Macro buttons | Your own one-click G-code commands (G-code machines; set up in Devices). |
| **Devices** / machine list / **Connect** | Choose and connect to a laser; see [[Machines and Devices]]. |

## Start From and Job Origin

**Start from** (in the Laser panel) decides where on the machine a job runs:

- **Absolute Coords** - exactly where it sits on the bed in your design (the default).
- **Current Position** - wherever the laser head is now. Jog the head to the spot, then Frame and Start.
- **User Origin** - at a point you saved earlier. In the **Move** tab, move the head to the spot and click **Set User Origin**; **Go to User Origin** takes the head back there, and so does **Go to Origin** while this mode is chosen.

For the last two, **Job origin** (the 3 × 3 dots) picks which point of the job goes there: a corner, the middle of an edge, or the centre. Frame, Start and Save G-code all follow this setting, and BurnCraft warns if the job would then run off the work area. With **Cut Selected Graphics**, the job origin is a point of the selected shapes. The camera target and **Run in Sections** always use absolute positions.

## Preview

**Laser → Preview** (`Alt+P`) shows every burn line, the travel moves (with **Show travel**) and an **estimated time**. Press **Play** to simulate the job: the head moves along it at the speeds it will run, at 1× up to 100× real time, showing the elapsed time and what it's doing (layer, cutting or moving, speed and power). **Stop** goes back to the start, and you can drag the slider to any point. Switch from **Lines** to **Realistic** to see the job burned into a chosen material. From the preview you can also **Frame** and **Start**.

Check the preview for: shapes on the wrong layer, layers with Output off (reported at the top), missing fills (open shapes can't be filled), and the total time.

## Cut order

**View → Show Cut Order** numbers each cut on the design in the order it will run. At each cut's start there's an arrow showing which way it goes, and dashed lines show the moves between cuts. It follows the job exactly: layers in order, holes and inner parts before the shapes around them, then the nearest cut next. It covers cutting lines (Line and Fill + Line layers with Output on), one pass of each, and updates as you edit.

To choose where a cut starts and which way it runs, use the **Cut start** tool (on the tool strip, next to the Shape Builder). It shows the cut order while it's active:

- **Click** a shape's outline where its cut should start. A closed shape starts exactly there; an open line starts from its end nearest the click. Lead-ins and overcut follow the new start.
- **Shift+click** a shape to cut it the other way round.
- **Tools → Reverse Cut Direction** reverses the selected shapes, and **Tools → Reset Cut Start** puts them back to automatic.

The start point is kept with the shape: it moves, turns and resizes with it, and is saved in the project. Shapes with a start set by hand keep it; the rest are still ordered automatically around them.

## Check Design

**Laser → Check Design…** looks through the layers that will be output for problems that spoil a job, and lists each with the number of shapes it affects:

- **Open shapes on Fill layers** - they have no inside to fill. **Close** joins each one's ends.
- **Open shapes on cutting layers** - fine for score lines, but a part cut with one won't drop out. **Close** joins the ends.
- **Duplicates** - the same shape twice on a layer, so it's cut twice. **Delete copies** keeps one of each.
- **Shared edges** - lines of different shapes on top of each other (two squares side by side, say), so those lines are cut twice.
- **Tiny shapes** - smaller than 0.1 mm, usually left over from editing. **Delete** removes them.
- **Outside the work area** - shapes partly or wholly off the bed.

**Select** selects the shapes with that problem, to look at or fix by hand. The list updates as you edit.

## Before you start

1. **Laser → Check Design**, if the design came from another program.
2. Material flat on the bed, laser focused.
3. Air assist and extraction on.
4. **Frame** to check the position.
5. Lid closed, and stay with the machine.

## Run in Sections

For designs **taller than the bed** on machines with a **pass-through slot** or open bottom. **Laser → Run in Sections…**:

- The design is split into horizontal bands. Set the **section height** (how far you'll feed the material each time) and **Start at bed Y** (where each band is placed on the bed).
- Each section is listed with its own **Preview**, **Frame** and **Start** buttons, and is marked *(sent)* once run.
- Lines that fall exactly on a boundary are burned only once.
- **Registration marks** - small crosses beside the design at each boundary. After running a section, feed the material forward by the section height so the crosses sit at the shown bed Y; **Frame** the next section to check before starting. The next section burns the same crosses again, exactly on top if everything is lined up.

If you'd rather cut a big design into separate pieces that lock together, see **Split into Tiles** in [[Arranging and Nesting]].

## Production queue

**Laser → Production Queue…** burns several designs one after another, each as many times as you need: a batch of coasters, then tags, then signs.

- **Add This Design** adds a copy of the design open now (later changes to it don't affect the queue). **Add Files…** adds BurnCraft projects.
- Set each design's **Copies**; reorder with ▲ ▼ and remove with ✕.
- **Burn Next** asks to start the next piece: load the material first. **Frame Next** traces its outline with the laser off. A piece counts as done only when its job finishes; one that is stopped isn't counted.
- Serial numbers and CSV rows in variable text move on with each piece.
- **Start Over** sets everything back to none burned.

## Saving G-code

For G-code machines, **File → Save G-code…** writes the job to a file you can run from an SD card or another sender.

## After a job

If your design uses variable text with **Advance after each job** ticked, the serial number or CSV row moves on automatically - see [Text and Barcodes](Text-and-Barcodes#variable-text).
