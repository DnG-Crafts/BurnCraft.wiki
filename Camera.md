# Camera

A USB camera mounted over the bed lets you see your material on screen and place designs exactly on it.

Open the **Camera** tab (bottom right, or the camera icon on the toolbar).

## Set up

1. Click **⟳** to look for cameras, pick yours, and click **Start**. The live picture appears in the Camera panel.
2. Once the camera is aligned (below), tick **Show on bed** to see the picture under your design, and adjust its **opacity**.

On **macOS**, allow camera access when macOS asks. If BurnCraft was started from Terminal rather than as **BurnCraft.app**, macOS asks for **Terminal**. If you said no, turn it on in **System Settings → Privacy & Security → Camera** and restart BurnCraft. If a camera won't start, the reason is shown in red under the camera list.

## Align the camera (once)

The camera sees the bed at an angle; aligning maps its picture onto the bed accurately.

1. Cover the bed with scrap card or wood.
2. Set the **Target inset** (how far from the bed edges the target goes), and a low **power** and **speed** for marking.
3. Click **1. Mark target** - the laser marks a rectangle with crosses at its corners.
4. Click **2. Align…** and, in the window that opens, click the centre of each cross in the order asked (top-left, top-right, bottom-right, bottom-left). **Undo last click** if you miss.
5. Click **Save alignment**.

The camera picture now lines up with the bed. If you move or bump the camera, align again (**Forget** clears the old alignment).

## Detect items (for batch engraving)

With the camera aligned, lay your items (tags, coasters, pens…) on the bed and click **Detect items**. BurnCraft finds each one - even if they're turned at an angle - and outlines it with a jig slot rectangle (never burned). Then add your design to the selection and use **Arrange → Place on Each Slot** to put a copy on every item (see [Arranging and Nesting](Arranging-and-Nesting#place-on-each-slot-batch-engraving-on-a-jig)).

- Items should look clearly lighter or darker than the bed (a sheet of card under them helps).
- **contrast** - raise it if shadows or marks on the bed are picked up; lower it if items are missed.
- **min** - ignores anything smaller than this many mm².
