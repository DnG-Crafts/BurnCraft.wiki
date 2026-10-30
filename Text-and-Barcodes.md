# Text and Barcodes

## Adding text

Choose the **Text** tool (`T`) and click on the bed. In the text window type your text (several lines are fine) and choose:

- **Font** - any font installed on your computer, plus **BurnCraft Single Line** (see below).
- **Height** - the height of a capital letter in mm.
- **Bold** and **Italic**.
- **Alignment** (left, middle, right), **letter spacing** and **line spacing**.
- **Space between** - pair kerning: pick two neighbouring letters and widen or tighten the gap between just those two (a • marks adjusted pairs; **Reset all** clears them).
- **Shape** - straight, or on an arc (see below).
- **Insert a character** - every character the font has (swashes, symbols, accents) in a grid; click one to add it.

Double-click existing text to edit it. With text selected, the **edit bar** lets you change the font, size, alignment and spacing directly, and has two more options:

- **Upper Case** - shows the text in capitals without retyping it.
- **Welded** - joins overlapping letters into one outline. Use it with script fonts, otherwise the laser cuts every letter separately where they overlap.
- **Align X** (Left / Middle / Right) and **Align Y** (Top / Middle / Bottom) - set how lines line up and which point of the text stays put when it changes. With Left and Top, typing more text, adding lines or making it bigger keeps the top-left corner where it is; new text is placed with that point where you click. Changing the alignment itself never moves the text.

Text stays editable. **Edit → Split Text into Letters** makes each letter its own text, exactly where it was, to nudge or turn letters one at a time (curved text becomes outlines). Use **Edit → Convert to Path** if you want to edit the letter shapes themselves.

## Single-line font

**BurnCraft Single Line** is at the top of the font list. Its letters are single strokes rather than outlines, so the laser draws each letter once instead of tracing around it or filling it. It's ideal for fast engraving of serial numbers, labels and small text, and for galvo markers.

- Put single-line text on a **Line** layer - or on a **Fill** layer, where it's engraved as strokes automatically.
- Use a low power and fairly high speed, like a score line.
- Bold has no effect; italic slants the letters.

## Text on a curve

- **On an arc:** in the text window, set **Shape** to **Arc over** (around the top of a circle) or **Arc under** (along the bottom, letters upright) and choose the **circle radius**. Great for round coasters and badges.
- **Along any shape:** select the text and the shape you want it to follow, then **Tools → Put Text on Path**. Afterwards, double-click the text to change its **position along the path** or **flip** it to the other side.

## Fit text into a box

Select the text and a shape (for example a rectangle), then **Arrange → Fit Into Box**. The text is scaled, keeping its proportions, to fit inside the shape with a small margin, and centred.

## Monogram

**Tools → Monogram…** makes a classic three-letter monogram: enter the **first**, **last** and **middle** initials, pick a font and height, and choose a frame (**None**, **Circle**, **Ring** or **Diamond**). The large surname initial sits in the middle. It's added at the centre of the bed as a group.

## Variable text

Text and barcodes can contain fields that change for every job:

| Field | Becomes |
| --- | --- |
| `{serial}` | the current serial number |
| `{serial:0000}` | the serial number with leading zeros (here 4 digits) |
| `{date}` | today's date |
| `{time}` | the current time |
| `{row}` | the current CSV row number |
| `{Name}` | the value in the CSV column called *Name* (any column name works) |

Set the serial number and load a CSV file in the **Variables** tab. Tick **Advance after each job** to move on to the next number or row automatically after every job is sent - perfect for numbered tags or name badges from a spreadsheet.

## Barcodes and QR codes

**Tools → Barcode / QR Code…** (or the barcode button on the tool strip):

- **QR code** - enter a web address or any text; set its size.
- **QR code with logo space** - the same, but with an empty square in the middle for your logo. It uses the strongest error correction, so the code still scans. The window shows how big the space is; put a logo a little smaller than that in the middle.
- **Code 128** - a standard 1D barcode for part numbers (plain letters, digits and symbols); set the bar height.

Barcodes can use variable text fields too. Double-click a barcode to edit it.

**Tips:** engrave barcodes on a **Fill** layer, test that they scan with your phone before a big run, and keep QR codes at least about 15 mm across.
