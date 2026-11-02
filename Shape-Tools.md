# Shape Tools

These are in the **Tools** menu (several also on the tool strip and the right-click menu).

## Boolean operations

Select two or more closed shapes:

- **Weld / Union** (`Ctrl+W`) - merge into one outline.
- **Subtract** - cut the other shapes out of the bottom-most one (the one drawn first, or sent to the back).
- **Intersect** - keep only the area they all share.

Curves stay curves: welding two circles gives a few smooth arcs, not hundreds of tiny straight lines, so the cut is smoother and the job smaller. (Shapes too tangled to combine that way are combined as fine straight lines instead.) Everything built on these - Contour, Stencil, Inlay, the Art tab's shapes - benefits too.

## Shape Builder

The **Shape Builder** tool (`B`, on the tool strip next to the Knife) is a quicker way to combine overlapping shapes:

1. Choose the tool. Every area the shapes' outlines enclose is outlined in blue, including the overlaps. It works on all the shapes you can see; to work on just some of them, select two or more first.
2. Click an area, or drag across several, to **merge** them into one shape (shown green as you go).
3. Hold **Alt** and click or drag to **delete** areas instead (shown red).

| Before: every area outlined, the one under the pointer in green | After dragging across three areas: one merged outline |
| --- | --- |
| ![Shape Builder areas](images/shape-builder-areas.png) | ![Shape Builder result](images/shape-builder-merged.png) |

Each step replaces the selected shapes with the merged shape and what's left of the others, with no overlaps left behind, so nothing is cut twice. **Ctrl+Z** undoes a step. Press Esc when you're done.

## Blend and Clip

- **Blend Two Shapes** - select two shapes: the back one morphs into the front one in a number of in-between steps (10 to start with). It's a live effect on the first shape, so you can change the number of steps later in the Shape tab; the end shape moves, turns and scales with it, and removing the Blend effect gives it back as a shape of its own. Good for line-art engraving, concentric patterns and shading.

  ![A circle blended into a rectangle in 10 steps](images/blend.png)

- **Clip to Top Shape** - select shapes and, in front of them, a closed shape: only what's inside it is kept (lines are trimmed, outlines are cut to it). It's a live effect, so removing the **Clip** effect in the Shape tab brings the rest back. (For pictures, use **Crop / Clip Image to Shape**.)

## Offset

**Offset Shapes…** (`Alt+O`) draws a new outline a set distance outside (positive) or inside (negative) the selection, with rounded corners. Tick **Delete original shapes** to replace them. Use it for borders, outlines around text, and making a backing shape.

## Cut Box

**Tools → Cut Box…** adds a rectangle around the selection (or around the whole design if nothing is selected), a set **margin** outside it and with an optional **corner radius**, to cut the piece free after engraving it. It goes on a **new layer that cuts after all the others** (set that layer's speed and power to cut through), or on a layer you choose.

## Path tools

- **Break Apart** - split a shape made of several outlines (like text or an imported logo) into separate shapes. A shape that's a single outline, such as a rectangle, is split into its separate lines and curves instead (a rectangle becomes its four sides).
- **Auto-Join** - join open lines whose ends meet into continuous paths.
- **Close Paths** - close open shapes so they can be filled.
- **Reverse Direction** - change which way the laser travels along a path (the shape becomes a path). **Reverse Cut Direction** does the same for cutting while keeping the shape as it is; **Reset Cut Start** puts the start point and direction back to automatic (see [Running Jobs](Running-Jobs#cut-order)).
- **Convert to Path** (Edit menu) and **Delete Duplicates** (Edit menu).

## Warp and Simplify

- **Warp…** - bend the selection: **Arch**, **Bulge**, **Taper / perspective** (also for tapered tumblers), **Wave**, **Bridge** (the bottom bows up), **Flag**, **Barrel** (fisheye), **Tuna can** (wrapped round a can on its side), **Title crawl** (receding into the distance), **Rays** (fanned out) or **3D rotate**. The design updates live while you adjust; **Cancel** puts it back.
- **Simplify / Smooth…** - fewer points and smoother curves, for traced or messy imported art. Also live.

## Live effects

In the **Shape** tab, a single selected shape can carry **live effects**: **Offset**, **Round corners**, **Warp**, **Simplify**, **Smooth**, **Radial repeat** and **Envelope** (and **Blend** and **Clip**, made with the commands above).

- **Radial repeat** - copies of the shape turned evenly round a centre below it, like petals or a rosette: set the number of copies and the radius, and tick **Weld** to join overlapping copies into one outline. Edit the shape and every copy follows.

  ![A circle repeated 8 times and welded into a flower](images/radial-repeat.png) ![The Radial repeat settings in the Shape tab](images/live-effects-panel.png)

- **Envelope** - bend the shape by dragging the handles of a grid over a preview of it in the Shape tab (1 × 1 up to 4 × 4 cells); the shape bends smoothly, without kinks along the grid lines. **Reset** puts the handles back.

  ![The Envelope's handle grid bending a circle](images/envelope.png)


 Add them with **Add Effect**, then adjust their settings at any time - the shape itself isn't changed, so nothing is lost by trying. They apply in order from the top; use ▲ ▼ to reorder and ✕ to remove. What you see is what burns. When you're happy, **Apply** builds them into the shape for good (it becomes a path). Slow effects (a welded repeat of many copies, a long blend) are worked out in the background: the plain outline shows for a moment and the window never freezes.

## Shadow / 3D

**Tools → Shadow / 3D…** adds to the selection, on a new layer:

- **Drop shadow** - a copy of the outline offset behind it.
- **Cast shadow** - a shadow lying on the ground behind, leaning sideways and flattened.
- **3D extrude** - the outline repeated behind, joined to the front by lines, for a block-letter look.

Engrave the shadow under the design, or cut it from a second material for layered work.

## Rhinestone template

**Tools → Rhinestone Template…** lays out holes for rhinestones on the selection: **along the outline**, in **two rows**, or **filled** in a honeycomb. Set the **hole size** (the stone plus a little room - about 3.2 mm for SS10 stones) and the **gap** between holes. Cut the holes from template material, brush the stones into them and lift them with transfer tape. The holes go on a new layer; the original shapes stay, so hide or delete them before cutting.

## Lattice

**Tools → Lattice…** cuts a grid of square holes into the selected shape, keeping a solid **bar** between holes and round the edge: vents, speaker grilles, decorative panels.

## Knockout (recess)

**Tools → Knockout (Recess)…**: select a large shape and the pieces that should sit in it. A recess the shape of the pieces is cut into the large one, with a **gap** round them (allow for the laser's kerf), so they drop in. The pieces stay where they are.

## Hatch fill

**Tools → Hatch Fill…** fills the selection with parallel lines at a chosen **spacing** and **angle**, optionally **cross-hatched**, on a new layer. Burned as lines, a hatch fills an area quickly, or gives an engraved, cross-hatched look.

## Pierce points

**Tools → Pierce Points…** puts a small dot where each selected outline starts, on a new **Pierce** layer. Burn that layer first, with more power or several passes, so each cut starts cleanly through thick material.

## Stencil Bridges

**Stencil Bridges…** - when you cut a letter like **O**, **A**, **B** or **8** out of a sheet, its middle falls out. This adds thin bridges across every shape with a hole so the middles stay attached. Choose the **bridge width** and whether bridges run **vertically** or **horizontally**. Works on text and any closed shape.

## Contour Cut Line

**Contour Cut Line…** draws a cut line around the selection at a set **distance** - for stickers, magnets, badges and shaped coasters. Pieces close together are wrapped in one outline; holes inside are ignored. Pictures are outlined around everything that isn't white, so this works for a photo or logo on a white background too. The line goes on a new Line layer.

## Inlay

**Inlay…** turns the selected shapes into a matching pair:

- a **pocket** (where the shapes were) to cut out of the base material, and
- an **insert** (placed beside it) to cut from the inlay material.

Both are adjusted for the laser's **kerf** (the width of the cut), so the insert fits tightly. Add **clearance** for room for glue, or a negative value for a press fit. **Mirror the insert** if you'll glue it in face down. Find your kerf with the **Kerf** test pattern ([Makers and Generators](Makers-and-Generators#test-patterns)).

## Rubber Stamp

**Rubber Stamp…** makes a stamp from the selected design (text or shapes):

- The design is **mirrored**, because stamps print reversed.
- Everything around it is engraved away (the **background**), leaving the design raised.
- A **shoulder** band around the design is engraved at half power, giving the raised parts a sturdier sloped base.
- A **cut line** around the stamp with a set **border**.

Each part goes on its own new layer (background and shoulder as Fill, the cut as Line), beside your design. Engrave the background deep with several passes on laser rubber, then cut.

## Round corners

**Round All Corners** rounds every corner in the selection with the radius set under the tool strip. To do corners one at a time, or make chamfers, use the **Round corner** tool - see [Drawing and Editing](Drawing-and-Editing#corners).
