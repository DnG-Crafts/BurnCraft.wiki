# Parametric Design

Parametric design lets you build a design around **numbers you can change later**. Lock a panel's width to `width`, keep a hole `inset` mm from the edge, then change `width` and the whole design updates.

Open **Arrange → Parameters & Constraints…**.

## Parameters

Named values such as `thickness = 3` or `width = 200`. Click **Add parameter**, then type a name and a value.

A value can be a **formula** using parameters **above** it:

| Name | Value | Result |
| --- | --- | --- |
| `thickness` | `3` | 3 |
| `slot` | `thickness + 0.2` | 3.2 |
| `width` | `200` | 200 |
| `inset` | `width / 10` | 20 |

Formulas can use `+ - * /`, brackets, and minus signs. The result is shown next to each one; a red **?** means the formula has a mistake (for example a name that doesn't exist yet).

## Constraints

A constraint **locks** a size or a distance. Its value can be a plain number or a formula using the parameters.

**To add one:**
- Select **one** shape or group, then **Lock width** or **Lock height**. Choose which edge stays still when it changes size (left, centre or right; top, middle or bottom).
- Select **two** shapes or groups, then **Lock distance across** or **Lock distance down**. The larger one is the **reference**; the smaller one **moves** to keep the distance. Choose which points it's measured between (for example from the panel's right edge to the hole's centre).

New constraints start at the current measurement. Type a new value or formula and the design changes to match.

**How they behave:**
- If you move the reference shape, the shapes locked to it follow.
- A locked shape snaps back if you drag or resize it the wrong way - change the constraint's value instead, or untick it to switch it off.
- A constraint acts on the shape's whole **group**, just like selecting does.
- Constraints on deleted shapes are removed.
- Problems (a broken formula, a locked shape, or constraints that fight each other) are listed in the window.

Constraints are drawn on the canvas as **blue dimension lines** with their values. Turn them off with **View → Show Constraints**.

## Example: a box panel with a slot for any material

1. Draw the panel (rectangle) and a slot (small rectangle) inside it.
2. Add parameters: `thickness = 3`, `slot_w = thickness + 0.15`.
3. Select the slot → **Lock width** → value `slot_w`, keep the **centre** still.
4. Select the panel and the slot → **Lock distance across**, from the panel's **left** to the slot's **centre** → `40`.
5. Switching to 6 mm plywood? Change `thickness` to `6` - the slot widens and stays centred 40 mm in.

Parameters and constraints are saved with your project and can be undone like any other edit.
