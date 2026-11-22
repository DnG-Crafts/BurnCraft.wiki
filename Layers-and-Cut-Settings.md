# Layers and Cut Settings

In BurnCraft, **colour means settings**. Every shape is on a layer (one of the palette colours), and each layer has its own mode, speed, power and so on. Put everything you want cut on one colour, everything you want engraved on another.

## The palette

![The palette with four layers and the + button, above the layer list and the current layer's settings](images/layers.png)

The colours are at the top of the **Cuts / Layers** tab, above the layer list.

- A new design starts with one layer, **01**. Press **+** to add a layer: it gets the next number (up to 255) and a colour unlike the ones already there, and becomes the current layer. Layers with shapes on them always show; any layer used in an opened or imported project appears automatically.
- Click a colour to move the selected shapes onto it; new shapes are drawn on the current layer (outlined in the palette). You can also right-click the selection on the design and use **Move to Layer**, which lists the layers by colour (the selection's own ticked) and has **New layer** to put it on a layer in a new colour.
- **Right-click** a colour to change it with a colour picker, go back to its **Standard colour**, or **Remove layer**. You can also right-click a layer's name in the layer list to remove it. An empty layer goes straight away; if it has shapes on it, you're asked whether to **move them to another layer** or **delete them too**. Any layer can be removed, 01 included, as long as one is left. **Ctrl+Z** brings a removed layer back. You can also change the current layer's colour with the **Layer Color** button under the layer list. The colour is saved with the project and used everywhere: the design, the preview, and SVG / DXF exports.
- Dimensions, jig slots and camera-detected items go on two hidden **tool layers (Tool1, Tool2)**. They show on the design and in the layer list, but are **never sent to the laser**: their Output is locked off, even in projects imported from other programs. They aren't in the palette.

## The Cuts / Layers list

Each layer that has shapes on it appears as a row:

| Column | Meaning |
| --- | --- |
| Layer | Its name. Click to make it the current layer; double-click to open the Cut Settings Editor. |
| Mode | Line, Fill, Fill + Line or Image (see below). |
| Spd/Pwr | Speed (in the machine's speed units, mm/s or mm/min) and maximum power (%). Double-click to edit everything. |
| Output | Untick to skip this layer when running the job. Its shapes are drawn faded. |
| Show | Untick to hide the layer on the design. |
| Air | Air assist on or off. |

Below the list are quick settings for the current layer: speed, power (min/max), pass count and interval. **Edit cut settings…** opens the full editor.

Jobs run the layers **in number order** (01 first, then 02, …) - so put engraving on lower-numbered colours and cutting on higher ones, and parts won't move after they're cut free.

## Modes

- **Line** - the laser follows the outlines. Use for cutting and scoring. Inner shapes (holes) are cut before outer shapes, and parts are ordered so the head doesn't wander.
- **Fill** - engraves the inside of closed shapes line by line, like a printer. Holes stay empty. Open lines and single-line text on a Fill layer are engraved as strokes. On the design, shapes on a **Fill** layer are drawn solid in the layer's colour; on a **Fill + Line** layer they're shaded lighter inside with the cut line round them, so you can see what will be filled and what cut.

  ![Layer 01 (the title) on Fill is drawn solid; layer 04 (the small text) on Fill + Line is shaded with its outline; the Line layers stay outlines](images/fill-layers.png)

- **Fill + Line** - fills, then cuts or scores the outline.
- **Image** - engraves pictures. Vector shapes on an Image layer aren't output.

## Cut Settings Editor

### Common

| Setting | What it does |
| --- | --- |
| Name | A name for the layer (shown in the list and exported to DXF). |
| Mode | As above. |
| Speed | In the machine's speed units (mm/s or mm/min, set in Devices). Faster = lighter mark. |
| Max Power / Min Power | Percent. On Ruida controllers, min power is used at corners and when slowing down; set it a little lower than max. |
| Number of Passes | Repeat the layer this many times (for cutting thick material). |
| Z offset | G-code machines with the Z axis enabled (Devices): raise (positive) or lower the laser this far for the layer, from where it was focused. |
| Z step per pass | G-code machines with the Z axis enabled: lower the laser this far after each pass, to follow a cut down into thick material. |
| Air Assist | Turns the air pump on for this layer. |
| Frequency | Pulse frequency (kHz) for galvo / fiber lasers. |
| Perforate | Cut in dashes: cut a length, skip a gap, repeat. For fold lines and tear-offs. Line modes only. |
| Output / Show | As in the list. |

### Cut (Line and Fill + Line)

| Setting | What it does |
| --- | --- |
| Kerf Offset | Moves the cut line outward (positive) or inward by this much, to make up for the width of the beam so parts come out exactly the right size. Find your kerf with the Kerf test pattern. |
| Tabs per shape / Tab size | Leaves small uncut bridges so parts don't fall through the honeycomb. Snap them out afterwards. |
| Skip inner shapes | Don't put tabs on holes. |
| Lead-In | Starts each cut this far away, in the scrap, so the start mark isn't on the part. |
| Overcut | Closed cuts carry on this far past where they started (along the outline again), so the part drops out cleanly instead of hanging on at the start. 0.5 to 1 mm is usually enough. |
| Laser on delay | G-code machines: at the start of each cut the laser stays on this long (ms) before the head moves, to pierce thick acrylic or wood. On GRBL the laser switches to constant power (M3) for the pause. |
| Laser off delay | G-code machines: at the end of each cut the laser stays on this long (ms) before turning off. |

### Fill and Image

| Setting | What it does |
| --- | --- |
| Interval | Distance between engraved lines. Lines per inch is shown next to it. 0.1 mm is a good start. |
| Bi-directional | Engrave in both directions (faster). Turn off if left-to-right and right-to-left lines don't line up. |
| Overscanning | Lets the head run past each line before turning, so engraving edges are crisp. |
| Image Mode | Dithering for pictures - see [[Images and Photos]]. |
| Scan Angle | Engrave at an angle instead of horizontally. |
| Cross-Hatch | Engrave a second time at 90° for an even, darker fill. |
| Fill Style | **Scan lines** (normal) or **Offset (contours)** - rings that follow the outline inward. Offset is much faster for thin text and outlines, and looks great on galvos. |

**Reset to defaults** puts the layer back to standard settings.

## Material Library

Found good settings? In the **Material Library** tab, type a name (e.g. *3 mm birch - cut*) and click **Save layer** to store the current layer's settings. Later, select a layer and click **Apply** next to a saved entry.

## Finding settings

Run a **Material Test** (Tools menu) on a scrap of each new material - see [Makers and Generators](Makers-and-Generators#test-patterns). Good starting points for a 40–60 W CO2 laser on 3 mm plywood: engrave at 300 mm/s 20–25 %, cut at 15 mm/s 60–70 %, with air assist. Every machine is different, so always test.
