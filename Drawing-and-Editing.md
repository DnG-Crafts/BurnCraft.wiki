# Drawing and Editing

## Drawing shapes

Pick a tool on the left strip (or press its key) and drag on the bed.

- **Rectangle (`R`)** and **Ellipse (`E`)** - drag from corner to corner. Hold **Shift** for a square or circle. Rectangles can have rounded corners (Shape tab → Corner radius).
- **Polygon (`P`)** and **Star (`S`)** - drag out from the centre. Set the number of sides or points (and the star's inner size) in the boxes under the tools, or afterwards in the **Shape** tab.
- **Line (`L`)** - click to place points. Double-click or press **Enter** to finish an open line; click the first point again to close the shape.
- **Text (`T`)** - click where the text should go. See [[Text and Barcodes]].

New shapes go on the **current layer** - the colour outlined in the palette.

### Symmetry drawing

**View → Symmetry** repeats everything you draw while you draw it:

- **Mirror left–right**, **Mirror top–bottom**, or **Four-way mirror**.
- **Radial (mandala)** - choose how many copies go round the centre, and optionally **mirror alternate slices** for a kaleidoscope effect.

Dashed blue lines show the mirror lines or slices, and faint copies follow your drawing. Use **Centre on the bed** or **Centre on the selection** to move the centre. The finished shape and its copies are grouped. Set it back to **Off** when you're done.

## Selecting

- Click a shape's **line** to select it; **Shift+click** to add or remove shapes. Clicking *inside* a shape selects it only when it's drawn filled (a Fill or Fill + Line layer, or a picture); the empty middle of a shape on a Line layer lets clicks through to whatever is underneath. When lines overlap a filled shape, the line wins, so you can always reach shapes that are under others.
- **Drag a box** on empty space to select several shapes. Dragging **left to right** (solid box) selects only shapes entirely inside it; dragging **right to left** (dashed green box) selects every shape the box touches. Hold Shift to add to the selection.
- **Ctrl+A** selects all; **Edit → Invert Selection**, **Select All in Current Layer** and **Select Open Shapes** are in the Edit menu.
- Clicking any part of a **group** selects the whole group.

## Moving, resizing and rotating

With the **Select** tool:

- **Drag** a shape's line (or a filled shape's inside), or the **centre handle** of the selection, to move it. **Arrow keys** nudge 1 mm (**Shift** 10 mm, **Ctrl** 0.1 mm).
- **Corner handles** resize proportionally; hold **Ctrl** to stretch freely.
- **Side handles** stretch in one direction only.
- The two **small handles** on the top edge and the right edge **slant** (shear) the selection: the top one slides the top edge sideways, the right one slides the right edge up and down. (Holding **Alt** on a side handle does the same.)
- The side, slant and centre handles hide on very small selections so you can still move them.
- The **circle above** the selection rotates it; hold **Shift** for 15° steps.
- For exact values, type into the **edit bar** (X, Y, W, H, rotate).

The mouse pointer changes to show what a drag will do.

### Snapping and guides

- **Snap to Objects** (View menu) snaps to other shapes' corners, centres and points. **Snap to Grid** snaps to the grid.
- **Smart Guides** (View menu) show lines when the shape you're moving lines up with other shapes, the bed or guides, and snap to them.
- Drag from a **ruler** to make a guide line. **View → Clear Guides** removes them all.

### Locking

**Edit → Lock** stops shapes being moved, resized or rotated by accident. **Unlock** frees them.

## Editing nodes

The **Edit nodes** tool (`N`) shows a shape's points:

- Drag a point to move it, or drag its handles to change a curve.
- **Double-click** an edge to add a point.
- Click a point and press **Delete** to remove it.

Rectangles, ellipses and other basic shapes become free paths when you edit their nodes.

## Corners

- **Tools → Round All Corners** rounds every corner of the selection with the radius set under the tool strip.
- The **Round corner** tool works one corner at a time. With it selected, each corner shows a marker (filled if already rounded). Set the radius (or chamfer size) under the tools - choose **Round** or **Chamfer** with the two small buttons - then click a corner. Clicking a rounded corner again changes it; a radius of **0** makes it sharp again.

## Trim and Knife

- **Trim** - click a piece of an outline to delete it back to the nearest lines crossing it. Handy for cleaning up overlapping shapes into one outline.
- **Knife** - drag a line right across one or more shapes to split each in two.

Press **Esc** to go back to the Select tool.

## Dimensions and measuring

- **Measure (`M`)** - drag between two points to see the distance and angle. Nothing is added to the design.
- **Dimension** - drag between two points to add a labelled dimension line. It goes on a hidden tool layer, so it shows on the design but is never cut.

## Grouping, order and clipboard

- **Group** (`Ctrl+G`) / **Ungroup** (`Ctrl+Shift+G`).
- **Order:** `PgUp`/`PgDn` move forward/back; **Shift+PgUp**/**Shift+PgDn** to front/back.
- **Copy** (`Ctrl+C`), **Cut** (`Ctrl+X`), **Paste** (`Ctrl+V`, pastes at the mouse pointer), **Paste in Place** (`Ctrl+Shift+V`), **Duplicate** (`Ctrl+D`).
- **Edit → Delete Duplicates** removes shapes that sit exactly on top of each other (common in imported files, and they'd be cut twice).
- **Edit → Convert to Path** turns text, barcodes and basic shapes into plain editable paths.

## Undo

**Ctrl+Z** undoes and **Ctrl+Y** redoes. The **History** tab lists every edit by name; click one to jump back (or forward) to it.
