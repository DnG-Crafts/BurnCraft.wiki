# Rotary

A rotary turns round objects - tumblers, glasses, bottles, rolling pins - under the laser so you can engrave all the way around them.

Open **Laser → Rotary Setup…** (`Ctrl+Shift+R`).

## Settings

- **Enable rotary** - also switchable with the **Rotary** checkbox in the Laser panel.
- **Type:**
  - **Roller** - the object rests on two rollers. Enter the **roller diameter** (the driven roller, not the object).
  - **Chuck** - the object is held at one end and turns directly. Enter the **object diameter** at the spot being engraved, or its **circumference** (easier to measure with a tape round the object): each updates the other.
- **Travel per rotation** - how far the controller moves the rotary's axis for one full turn. Use **Rotate once** to test: the object should turn exactly one full turn. Adjust until it does.
- **Axis:**
  - **Replaces Y** - the rotary is plugged in where the Y motor was (most CO2 machines and diode lasers).
  - **A axis (4th axis)** - for controllers with a separate rotary output (4-axis GRBL boards).
  - **Z axis** - for a rotary (usually a chuck) wired to the controller's Z output. While the rotary is on, layers' Z offsets and steps aren't sent, since Z turns the rotary.

## Using it

1. Design flat, at true size - the height of your design wraps around the object.
2. BurnCraft warns if the design is taller than the object's circumference.
3. Put the object on the rotary, focus on its top, and **Frame** - framing is scaled the same way as the job.
4. **Start**.

For tapered tumblers, pre-distort the design with **Tools → Warp… → Taper** so it comes out straight.

Rotary isn't available for galvo lasers yet.
