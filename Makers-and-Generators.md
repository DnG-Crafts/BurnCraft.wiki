# Makers and Generators

## Makers window

**Tools → Makers: Box, Puzzle, Gears, Sign…** has five tabs. Parts are created as a group on a Line (cut) layer, near the top-left of the bed.

### Box

Finger-jointed boxes:

- **Width × depth × height**, **measured** on the **inside** or **outside**.
- **Lid:** closed, or open top.
- **Material thickness** - measure your sheet; it's rarely exactly the nominal size.
- **Finger width** - adjusted per edge so every edge has a whole, odd number of fingers.
- **Kerf** - the width of the laser cut. Parts grow by half of it so joints are snug (often 0.05–0.2 mm).

### Living hinge

A pattern of staggered cuts that makes wood or acrylic bend. Set the **area**, **cut length**, **bridge between cuts** and **line spacing** (closer lines bend more but are weaker). Cuts run up and down; the material bends left–right. Place the pattern over the part of a panel that should flex.

### Jigsaw puzzle

Any **width × height** and number of **pieces across × down**, **knob size**, and **corner radius**. **Shuffle** gives a different random cut. Select a photo before opening the window and the puzzle is sized and placed over it: engrave the photo, then cut the puzzle.

### Gears

Involute spur gears that really mesh:

- **Teeth**, **Module** (tooth size: pitch diameter ÷ teeth - gears must share a module to mesh), **Pressure angle** (20° is standard).
- **Bore** (centre hole) and optional **keyway**.
- **Second gear teeth** - makes a matching gear. The window tells you how far apart to mount them (centre to centre) and the ratio.

### Sign / plaque

- **Shape:** rectangle, rounded, oval or plaque (corners cut inward), with **width × height** and corner size.
- **Text** and **font**, with a maximum **text height** - it shrinks automatically if it wouldn't fit.
- **Border** - an engraved band set in from the edge (width 0 for none).
- **Mounting holes** - 0 to 4, with diameter and distance in from the edge.
- **Edge-lit base** - adds a tab under the sign and a slotted base plate for an LED-lit acrylic sign (set the material thickness).

The outline and holes go on a cut layer; the border and text on an engrave (Fill) layer.

### Packaging

Flat nets for card and thin board, with fold lines:

- **Tuck-end box** - four walls, a glue tab, and closing panels with tuck flaps and dust flaps. Set **width × depth × height**, the **glue tab** and **tuck flap**.
- **Pillow box** - curved end caps that fold in.
- **Envelope** - a pocket with four flaps; the top one seals.

The outline goes on a cut layer. The fold lines go on their own **Score** layer, set to low power so they mark the card without cutting through: test it on your card and adjust the power or speed. The window shows the size of the flat net.

## Test patterns

**Tools → Material Test…** (also on the toolbar) helps you find the right settings. Each tab can be previewed, framed and run.

- **Speed × power** - a grid of squares: power changes down the rows, speed across the columns, all labelled. Fill or Line mode, cell size, passes and interval are adjustable. Run this for every new material.
- **Line interval** - filled squares at different line spacings. Pick the coarsest one that still looks solid; it'll engrave fastest.
- **Focus** - lay your material on a ramp (one end on the bed, the far end raised by the **rise** you enter). The laser draws a line along it with height labels; where the line is thinnest is your best focus height.
- **Kerf** - cuts a strip into equal pieces. Push the pieces together and measure them: **kerf = (strip width − measured width) ÷ number of pieces**. Use the result in the Box maker, Inlay and the Kerf Offset setting.

## Art tab

![The Art tab: the shape library's Square group, and the other groups below](images/art-tab.png)

The **Art** tab (the **Art** button on the right-hand ribbon) has:

- **Shapes** - over 100 shapes in ten groups: Square, Rectangle, Polygon, Triangle, Circle, Ellipse, Heart, Star, Arrow and Others. Squares, rectangles, circles, ellipses and hearts come plain and with decorative edges (scalloped, wavy, zigzag, pinked, stamp, ticket…). Set the **Size** (the longer side), then click a shape to add it at the centre of the bed on the current layer. Every one is a clean cut line, built from geometry.
- **Borders** - 18 strips (scallops, waves, zigzag, torn paper, grass, picket fence, castle, bead/heart/star chains, bunting, lace, flowers…). Set the **Length** and **Height**; the pattern repeats to fill the length.
- **Templates** - ready-made blanks: round, square and hexagon coasters, ornament, keychain, dog tag, luggage tag, bookmark and name plate. Click one to add it at the centre of the bed.
- **Product templates** - the outline of a T-shirt, baby bodysuit, mug wrap, tote bag, open greeting card or cushion in common sizes, with an inner box showing where a design usually goes. They go on tool layer **Tool1**, so they're shown but never sent to the laser; delete them when you're done.
- **Sign / plaque** and **Monogram** - open the sign maker and the monogram tool.
- **My art folder** - click **Choose…** to pick a folder of your own SVG, DXF, PDF, AI, LightBurn and image files. It's searched and shown with previews; click a file to import it.
