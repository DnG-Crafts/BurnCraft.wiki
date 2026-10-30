# Images and Photos

## Importing a picture

**File → Import** (`Ctrl+I`) or drag a PNG, JPG, BMP, GIF or TIFF file onto the window. Resize it like any shape. Transparent parts (and a removed background) show the bed through them, and never burn.

A window first asks **how you'll use it**, with a preview:

- **Engrave the picture** - burned as an image; nothing is cut.
- **Engrave and cut round it** - the picture, plus a cut line round it (shown in red), grouped together: badges, magnets, ornaments, stickers on wood.
- **Cut the outline only** - just its outer shape, cut from the material.
- **Trace cut lines** - cut lines round each dark part of the design (every letter, every star), e.g. to cut lettering from a picture of a printed bag or a logo. The preview shows the lines in red as they'll be cut. **Threshold** sets what counts as dark (**Auto** picks it for you); tick **Add the picture too** to also add the picture, to engrave or as a guide. The lines go on a line layer.

For the cleanest trace of a design on a product photo, tick **Remove background** first: the backdrop (and anything joined to it in the same colour) is cleared, so only the design is traced.

Tick **Remove background** to clear a plain backdrop (white, or any one colour) from the edges inwards, so it isn't burned and the cut line follows the subject; the **Tolerance** sets how different a colour may be and still be cleared. Anything that's left over can be cleaned up afterwards with the image eraser. **Cut margin** (0 to start with) moves the cut line out from the picture. Pictures come in at 150 DPI, at most 200 mm across, 10 mm in from the bed's top-left corner. The picture goes on an image layer and the cut line on a line layer.

## Engraving a photo

1. Put the picture on its own layer and set that layer's **Mode** to **Image**.
2. In the **Cut Settings Editor** (double-click the layer) choose an **Image Mode**:
   - **Threshold** - pure black and white; good for logos and line art.
   - **Ordered** - a regular dot pattern.
   - **Floyd–Steinberg**, **Atkinson**, **Jarvis**, **Stucki** - error-diffusion dithering, the usual choice for photos. Atkinson gives more contrast; Jarvis and Stucki are smoother.
   - **Grayscale** - the laser's power follows the darkness. Only on G-code machines that can vary power along a line.
3. Set the **Interval** (line spacing). Smaller is finer and slower; 0.1 mm (254 lines per inch) is a good start for wood.
4. Turn on **View → Burn Preview** to see on the design how the picture will actually burn at that interval.

### Adjusting the picture

Select the picture and open the **Shape** tab:

| Setting | Does |
| --- | --- |
| Brightness, Contrast, Gamma | The usual photo controls. Most photos need more contrast and a lighter gamma than you'd think to engrave well. |
| Effect | **Sketch** (pencil drawing), **Line Art** (bold outlines) or **Edges** (outline only). |
| Sharpen | Crisper detail; engraving softens edges, so a little helps. |
| Remove background | Turns a plain background white so it doesn't burn. |
| Auto levels | Stretches the picture to the full black-to-white range. |
| Invert | Swaps light and dark (for dark materials such as slate or black anodised aluminium). |
| Show as it will burn | Previews the dithered result on the canvas. |

### Seeing the result

Press **Alt+P** for **Preview**, then switch from **Lines** to **Realistic** and pick a material (birch plywood, walnut, slate, black anodised / acrylic, clear acrylic, leather, cardboard) to see the photo burned in. Large photos are handled at full size; the preview may take a second.

## Cropping and clipping

Select the picture and a closed shape on top of it, then **Tools → Crop / Clip Image to Shape**. Only the part inside the shape stays (a rectangle crops; a circle or heart makes a shaped photo). The shape is removed. **Tools → Remove Image Clip** brings back the whole picture.

## Image eraser

Choose the **Image eraser** tool on the left strip. Under the tools, pick how it works:

- **Brush** - set the brush size and drag over a picture to rub parts of it out, handy for removing a stray background object.
- **Colour** - click an area of a picture, such as a white background, to clear it and everything touching it that's the same colour. **Tolerance** sets how different a colour may be and still count; tick **All** to clear that colour everywhere in the picture, not just the area you clicked.

Erased parts never burn. If pictures are selected, only they are erased; otherwise any picture under the pointer. **Ctrl+Z** undoes.

## Tracing

**Tools → Trace Image…** turns a picture into vector lines you can cut, fill or engrave. While the window is open, the lines it will make are shown in yellow on the design itself, updating as you change the settings:

- **Make: Outlines** - closed outlines round the dark areas, to cut or fill. **Centre lines** - one stroke along the middle of each line instead, so line art (a signature, a sketch) is engraved once rather than outlined on both sides.
- **Trace: Dark areas** with a **Threshold** (what counts as dark; **Auto** picks the level that best splits the picture), or **Object on a plain background** for a photo of a real thing: the background is found from the picture's edges and left out, giving a clean cut line round the object. Its **Background tolerance** sets how different the object must be.
- **Smooth curves** - outlines are found between the pixels, using the picture's own soft edges, and fitted with smooth curves while real corners stay sharp: no stair-steps, and fewer, smoother moves for the laser. Untick it for straight lines along the pixels (pixel art).
- **Accuracy** - how far the lines may stray from the picture; larger is smoother, with fewer points.
- **Ignore smaller than** - drops specks. **Outside edges only** leaves out holes, e.g. for a cut line round a picture.

Tick **Delete the image afterwards** if you only want the lines.

## PixScan: a photo at true size

To place a design exactly on an object (a coaster, a phone case, an odd-shaped offcut) without a camera over the bed, use **Tools → PixScan (Photo to True Size)…**:

1. Choose **A4** or **Letter** and **Save Marker Sheet…**, then print it at **100% / actual size** (not "fit to page"). It has a black square in each corner.
2. Put the item on the sheet, inside the squares, and photograph it from straight above.
3. **Open Photo…**. BurnCraft finds the four squares; check each corner marker sits on the middle of its square, dragging any that don't.
4. **Place on the Bed** puts the straightened photo on the design area at its real size, on a layer that isn't burned. Lay your design over it, or trace round the object.

**Detail** sets how sharp the placed picture is (pixels per mm).

## Photo to Lines

**Tools → Photo to Lines…** (with one picture selected) redraws the picture as lines that burn quickly as vectors, also on galvos:

- **Spiral** - one continuous spiral from the centre that wiggles more where the picture is darker.
- **Waves** - rows of waves that get bigger and tighter in dark areas.
- **Stipple** - dots, closer together where the picture is darker. Set the dot size, and click **Shuffle** for a different pattern.

**Spacing** sets how far apart turns, rows or dots are; **Strength** sets how far dark areas push the line. The picture's brightness, contrast and effect settings apply. The lines go on a new Line layer; the photo itself stays, so hide or delete it.

## Shadow box

**Tools → Shadow Box…** (with one picture selected) splits the picture into **2–8 stacked plates** by brightness. The front plate has the largest opening, each plate behind it a smaller one, and the back plate is solid. Cut them from card or thin wood, stack them with spacers, and light from behind for a layered 3D effect. Set the **frame border** and **smoothing**; plates are placed in a row beside the picture.
