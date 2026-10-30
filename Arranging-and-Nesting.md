# Arranging and Nesting

Everything here is in the **Arrange** menu; the most common ones also have toolbar buttons.

## Align, distribute and dock

- **Align** - line up the selection's left edges, centres, right edges, tops, middles or bottoms, against the edges (or centre) of the whole selection. **Align Centres** does both centres at once, stacking everything on one centre point.
- **Distribute** - space three or more shapes evenly across or down.
- **Dock** - slide the selected shapes left, right, up or down until they're packed against each other at that side of the selection.
- **Make Same Width / Height** - resize everything (keeping proportions) to match the bottom-most shape in the drawing order.
- **Move to Bed Centre**.

## Mirror, rotate and order

- **Mirror Horizontally / Vertically** (also on the toolbar).
- **Rotate 90° clockwise / counter-clockwise**. Any other angle: type it in the edit bar's rotate box and press Enter.
- **Order** - bring to front, send to back, forward, backward (`PgUp`, `PgDn`, with Shift for front/back). The order matters for overlapping fills and for which shape shows on top.

## Arrays

- **Grid Array…** - copies in rows and columns with set horizontal and vertical gaps. Great for batches of tags or coasters.
- **Circular Array…** - copies around a centre point (total number of copies, centre X/Y), optionally **rotating** each copy to face outward.
- **Copy Along Path…** (Tools menu) - select a guide shape and the objects to copy (the largest shape is the guide); copies are spaced evenly all the way round a closed shape or end to end along an open one, optionally rotated to follow it.

## Nesting

**Nest Selected…** packs the selected parts into the work area to save material.

- **True shape** packs by the real outlines: parts tuck into each other's curves and notches, and small parts go inside holes in bigger ones. **Bounding box** is faster and lays rectangles in rows.
- **Spacing** - gap between parts (allow at least your kerf). **Edge margin** - gap to the edge of the bed.
- **Rotation** - 90°, 45° or 15° steps (finer finds tighter fits but takes longer). **Precision: Fine** packs tighter but is slower.

Groups are kept together. Parts that don't fit are left where they were and reported.

## Place on Each Slot (batch engraving on a jig)

Engrave the same design on many items at once - pens, coasters, phone cases, tags in a jig.

1. Mark where each item sits with a closed shape (a "slot"). Either draw the outlines and choose **Arrange → Mark as Jig Slots**, or let the camera find the items for you (**Camera → Detect items**, see [[Camera]]). Save the file to reuse the jig.
2. Select all the slots **and** your design.
3. **Arrange → Place on Each Slot…**: the design is copied onto the centre of every slot, turned to line up with the slot. Tick **Scale to fit each slot** (with a margin) for items of different sizes, and choose whether to keep the original.

Slots are never burned. To turn a slot back into an ordinary shape, select it and click a colour in the palette.

## Fit Into Box

Select a design and a shape to fit it into (the largest selected shape is the box), then **Arrange → Fit Into Box**. The design is scaled, keeping its proportions, to fit inside with a small margin, and centred.

## Split into Tiles

For designs bigger than your bed - a large sign, a wall map, a big puzzle. **Arrange → Split into Tiles…** cuts the selection into a grid of tiles whose seams are joints, so the pieces lock together when assembled.

- **Tiles across × down** - BurnCraft suggests enough tiles that each fits your bed, and warns if a tile would still be too big.
- **Joints** - **Dovetail**, **Puzzle knob** or **Straight**. Set the **joint size** and roughly how far apart joints are along a seam.
- **Spread tiles apart by** - gap between finished tiles.

Shapes are cut along the seams, open lines and single-line text are clipped, and every piece keeps its layer. Each tile is grouped: move one tile onto the bed, select it, and turn on **Cut Selected Graphics** in the Laser panel to burn just that tile. Pictures can't be split and are left as they are.

> Also see **Run in Sections** in [[Running Jobs]] - for machines with a pass-through slot, it burns a tall design in bands without cutting it apart.

## Parameters & Constraints

Lock sizes and distances, and drive them from named values. See [[Parametric Design]].
