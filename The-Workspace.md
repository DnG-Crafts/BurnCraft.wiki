# The Workspace

![The BurnCraft window: tool strip on the left, the design area, the Cuts / Layers and Art panels, and the ribbon down the right edge](images/main-window.png)

```
┌──────────────────── Menu bar: File  Edit  Arrange  Tools  Laser  View ───────────────────┐
│ Top toolbar: new/open/save, undo, clipboard, zoom, camera, devices, align …              │
│ Edit bar: X  Y  W  H  lock  rotate  Move/Size/Rotate/Shear  (text settings for text)     │
├──────┬──────────────────────────────────────────────┬────────────────────────────┬──────┤
│ Tool │                                              │ Upper panel (Cuts / Layers)│Ribbon│
│ strip│            Design area (the bed)             │ palette, layer list        │Layers│
│      │                                              ├────────────────────────────┤ …    │
│      │                                              │ Lower panel (Laser)        │Laser │
├──────┴──────────────────────────────────────────────┴────────────────────────────┴──────┤
│ Status line: cursor position, messages, selection size, zoom                              │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

## Menu bar

Hover from one open menu to the next to switch between them, as in any Windows program.

| Menu | What's in it |
| --- | --- |
| **File** | New, Open, Open Recent, Save, Save As, Import, Export SVG/DXF, Save G-code |
| **Edit** | Undo/Redo, Cut/Copy/Paste, Paste in Place, Duplicate, Delete, selection commands, Group, Lock, Convert to Path, Delete Duplicates |
| **Arrange** | Align, Distribute, Dock, Same width/height, Order, Mirror, Rotate, Move to Bed Centre, arrays, Nest, Place on Each Slot, Fit Into Box, Split into Tiles, Parameters & Constraints |
| **Tools** | Offset, Cut Box, Boolean, path tools, Round All Corners, text on path, Copy Along Path, Warp, Simplify, Stencil, Contour Cut, Inlay, Rubber Stamp, Trace, Photo to Lines, Shadow Box, Crop/Clip, Barcode, Monogram, Material Test, Makers |
| **Laser** | Check Design, Preview, Frame, Start, Run in Sections, Go to Origin, Rotary Setup |
| **View** | Zoom, Rulers, snapping, Burn Preview (shows pictures dithered as they'll burn), Smart Guides, Show Cut Order, Show Constraints, Symmetry, Clear Guides, grid spacing, units, work area |

## Top toolbar

Quick buttons for the most used commands: New, Open, Save, Import, Export; Undo, Redo; Cut, Copy, Paste, Delete; Zoom to bed, Zoom in/out, Zoom to selection; Camera, Devices, Settings, Material Test, Preview; Group/Ungroup; Mirror; Align and Distribute. At the end are on/off buttons for **Snap to Grid**, **Snap to Objects**, **Smart Guides**, **Show Cut Order** and **Burn Preview** (the same settings as the View menu; a lit button is on). Hover any icon to see what it does and its shortcut. On a narrow window the toolbar wraps onto a second row.

## Edit bar

Shows the selection's **X, Y, width and height**. Type a number and press Enter to move or resize exactly. The **lock** keeps the proportions when you change width or height. Type an angle in the **rotate** box and press Enter to turn the selection. The **Move / Size / Rotate / Shear** tick boxes choose what dragging the selection and its handles may do: untick one to stop it happening by accident (for example untick Move while adjusting a size). When text is selected, the edit bar also shows its font, size, bold/italic, alignment and spacing.

## Tool strip (left)

Drawing and editing tools, then quick buttons for common commands. If the window is short, the strip automatically uses two or more columns; you can also drag its edge to make it wider.

| Tool | Key | Use |
| --- | --- | --- |
| Select | Esc | Select, move, resize and rotate |
| Edit nodes | N | Move points and curve handles |
| Line | L | Click points; double-click or Enter to finish |
| Rectangle | R | Drag; Shift for a square |
| Ellipse | E | Drag; Shift for a circle |
| Polygon | P | Drag; set the number of sides below the tools |
| Star | S | Drag; set points and inner size below the tools |
| Text | T | Click where the text goes |
| Position laser | | Click to move the head there (laser off) |
| Measure | M | Drag to measure distance and angle |
| Trim | | Click a piece of outline to delete it back to the lines crossing it |
| Knife | | Drag a line across shapes to split them |
| Shape Builder | B | Click or drag across overlapping areas to merge them (Alt: delete) |
| Cut start | | Click an outline where its cut should start (Shift+click: cut it the other way round); shows the cut order |
| Dimension | | Drag to add a measured dimension (never cut) |
| Image eraser | | Rub out parts of a picture |
| Round corner | | Click corners to round or chamfer them one at a time |

Below the tools are buttons for Offset, Weld, Subtract, Intersect, Grid and Circular arrays, Trace and Barcode, and the corner radius used by the Round corner tool.

## Design area

The light (or dark) rectangle is your laser's bed at true size.

- **Zoom** with the mouse wheel; **pan** by dragging with the middle or right mouse button.
- **Rulers** run along the edges. Drag from a ruler to add a **guide line**; drag a guide back onto the ruler to remove it.
- **Right-click** a shape for a menu of common commands.
- Shapes on layers whose **Output** is turned off are drawn faded.
- While connected, a marker shows where the laser head is.

The design area can be light or dark independently of the program's theme (Settings → Design area).

## Right panels and ribbon

The two panels on the right are switched with the **ribbon** of icon buttons down the window's right edge. Its top group (Layers, Move, Console, Tips) chooses what the upper panel shows; below the line, its bottom group (Laser, Library, Art, Shape, Variables, Camera, History) chooses the lower panel. So you can keep the layers in view while running the laser, for example. The panel's title says what it's showing.

**Upper panel: Cuts / Layers, Move, Console, Tips**
- **Cuts / Layers** - one row per layer in use: mode, speed/power, output, show and air assist. Double-click a row to open the full **Cut Settings Editor**. See [[Layers and Cut Settings]].
- **Move** - head position, jog buttons, jog distance and speed, go to an X/Y position, Home, Unlock (GRBL).
- **Console** - G-code machines only: type controller commands such as `$$` and see the replies.
- **Tips** - how to use the tool you have selected (it follows you as you switch tools), plus general tips that work anywhere.

**Lower panel: Laser, Material Library, Art, Shape, Variables, Camera, History**
- **Laser** - choose a machine, Connect, Frame, Start/Pause/Stop, Go to Origin, Cut Selected Graphics, Rotary, Preview. See [[Running Jobs]].
- **Material Library** - save the current layer's settings under a name and apply them later.
- **Art** - ready-made blanks, a shape library and your own art folder. See [Makers and Generators](Makers-and-Generators#art-tab).
- **Shape** - properties of the selected shape: polygon sides, star points, corner radius, and image adjustments for pictures.
- **Variables** - serial numbers and CSV data for variable text. See [Text and Barcodes](Text-and-Barcodes#variable-text).
- **Camera** - camera overlay, alignment and item detection. See [[Camera]].
- **History** - every edit, newest last; click a line to undo or redo back to that point.

## Palette

The coloured squares at the top of the **Cuts / Layers** panel, above the layer list, are the design's layers: 01 to start with, **+** to add one (up to 255), and right-click a colour to change it or remove the layer. Clicking a colour moves the selected shapes to that layer, and new shapes are drawn on it. See [[Layers and Cut Settings]]. Dimensions and jig slots live on hidden tool layers that are never sent to the laser.

## Settings

The **Settings** icon opens: units (mm or inches), whether Y goes up or down, grid spacing, snapping, rulers, the program theme, the design area's colour, and [[Remote Monitoring]].
