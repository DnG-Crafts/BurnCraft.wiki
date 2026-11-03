# Files and Formats

## Projects

BurnCraft saves projects as **`.bcproj`** files. Pictures are stored inside the file, so a project is self-contained and can be moved to another computer.

- **File → New** (`Ctrl+N`), **Open** (`Ctrl+O`), **Save** (`Ctrl+S`), **Save As** (`Ctrl+Shift+S`).
- **File → Open Recent** lists your last 10 projects.
- **Open** also opens LightBurn (`.lbrn2`, `.lbrn`) RDWorks (`.rld`) and LaserPecker Design Space (`.lp2`) projects, as a new design that hasn't been saved yet; **Save** then asks where to save it as a `.bcproj`. To add one to the design you're working on instead, use **Import**.
- The window title shows `*` when there are unsaved changes; closing asks before throwing them away.

## Your work is safe

- **Auto-save:** unsaved changes are backed up every minute. If BurnCraft or your computer crashes, it offers to restore your design next time it starts.
- **Safe saving:** files are written to a temporary file first and then swapped in, so a crash during saving never damages your project.

## Importing

**File → Import** (`Ctrl+I`), or drag files onto the window. Imported shapes are added to the current design.

| Format | What comes in |
| --- | --- |
| BurnCraft projects (`.bcproj`) | Everything in the project, added to your design: shapes, groups, editable text, pictures, constraints and parameters. Layer settings come across only for layers you aren't using yet. (To work on a project on its own, use **File → Open** instead.) |
| SVG | Shapes and paths; colours become layers; text becomes outlines. |
| DXF | Lines, polylines (including arcs), circles, arcs, ellipses and splines; units are respected. |
| PDF and Adobe Illustrator (`.ai`) | Vector paths from the first page; colours pick layers. Older `.ai` files (Illustrator 8 and before, which are PostScript) are read like EPS. Text and pictures inside are reported but not imported - convert text to outlines before exporting from your drawing program. |
| EPS and PostScript (`.eps`, `.ps`) | What the file's PostScript fills and strokes, as outlines in their colours (which pick layers), at true size from the file's bounding box. Clip art from Illustrator, CorelDRAW and the like. Text and pictures are reported but not imported; clipping is ignored, so art it hides comes in too. If the PostScript stops on something BurnCraft can't run, what it drew up to there comes in, with a note. |
| Windows metafiles (`.emf`, `.wmf`) | Clip art and drawings from Office and Windows programs: outlines in their pen (or fill) colours, at true size, cut to their clipping. Pictures and text inside are reported but not imported. |
| Photoshop (`.psd`, `.psb`) | The flattened picture (what you'd see with every layer showing), imported like any picture to engrave or trace. Layers aren't read; 8- and 16-bit greyscale, RGB and CMYK files, saved uncompressed or with RLE (the default). |
| LightBurn projects (`.lbrn2`, `.lbrn`) | Layers and their settings, shapes, groups, paths, pictures and editable text. You can choose to bring in all layer settings or only for layers not already used. |
| LightBurn device files (`.lbdev`) and bundles (`.lbzip`) | Imported as machines, from the Devices window (**Import…**). |
| RDWorks projects (`.rld`, saved by RDWorks V8) | Each layer in RDWorks' layer list becomes a layer here, in the same order, with its colour, mode (Laser Cut becomes Line; Laser Scan becomes Image for pictures, otherwise Fill), speed, min/max power, output switch and scan interval. Lines and curves, text (as outlines), pictures, dots (as tiny 0.2 mm circles) and groups come in where they were on RDWorks' work area; if that was bigger than yours, the design is moved onto your bed. Other scan settings, layer priority and laser 2 power aren't read. Files from other RDWorks versions aren't supported yet. |
| LaserPecker Design Space projects (`.lp2`) | Shapes, paths, pictures and groups come in where they were on the LP2's work area. The app's layers become Fill (shapes set to fill), Picture, Line and Cut layers with their depth, power, passes and resolution. Text comes in as editable text in the same font and size (if the font isn't installed, the default font is used, with a note); curved text comes in straight. Hidden objects are kept on a hidden copy of their layer ("Fill (hidden)" and so on) that isn't shown or engraved. Skew is dropped. |
| BurnCraft device files (`.bcdev`) | Machines exported from BurnCraft (**Export…** in Devices), with every setting. |
| G-code (`.gcode`, `.nc`, `.gc`) | The moves made with the laser on, as lines (arcs included; mm or inches). Each power level goes on its own layer. |
| HPGL (`.hpgl`, `.plt`) | Plotter and cutter files: the lines drawn with the pen down. Each pen goes on its own layer. |
| Ruida job files (`.rd`) | The cut lines of each layer, in the layer's colour, placed using your machine's origin corner so they land where they'd burn. Speeds and powers aren't read back. |
| PNG, JPG, BMP, GIF, TIFF, TGA, WebP | Pictures - see [[Images and Photos]]. |

## Exporting

- **File → Export SVG…** - the design as an SVG for other programs.
- **File → Export DXF…** - polylines in mm, one DXF layer per BurnCraft layer (named after your layer, in its colour), for CAD programs and other laser software.
- **File → Save G-code…** - the job for G-code machines, to run from an SD card or another sender.
