---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Elegoo-Kit-Inventory]]"
tags: [breadboard, wiring, hardware]
---

# Breadboard Wiring

A solderless breadboard lets you plug components into a grid that's wired in fixed patterns underneath. Understanding *which holes are already connected to which other holes* is the prerequisite for every lab in this curriculum.

## Layout of the 830 tie-point breadboard

```
+-----+--------------------------------+-----+
| + - | a b c d e   . .   f g h i j    | + - |
| + - | a b c d e   . .   f g h i j    | + - |
| + - | ...                            | + - |
+-----+--------------------------------+-----+
```

- **Two outer columns on each side** = power rails. Red `+` rail and blue `-` rail. Each rail is one continuous strip from top to bottom (on most kits — some have a break in the middle, check yours).
- **Center body** = 30 numbered rows × 10 columns (a–j), split by a gully down the middle.
  - Within a row, columns **a–e are connected** to each other.
  - Columns **f–j are connected** to each other.
  - The gully **separates** the two halves of the row — this is what lets you straddle a DIP chip across the gully.

## Standard practice

1. Run a jumper from Arduino **5V → red rail** and **GND → blue rail**. Now every column on that rail is at the right potential.
2. Plug your components so they span columns that are *not* already connected (so the breadboard doesn't short them).
3. Use jumper wires across the gully when a component's legs would otherwise be on the same connected strip.

## The mistakes the curriculum highlights

From the curriculum's *Additional Learner Notes*:

> Double-check wiring before powering the circuit. Many issues are caused by misplaced wires or missing ground connections.

The two failure modes that account for most of the "my circuit doesn't work" cases:

- **Component leg in the wrong strip** — e.g., LED anode and cathode plugged into the same connected column, shorting them.
- **Missing ground** — the Arduino's GND not jumpered to the rail you're using as your ground, so the circuit has no return path.

See also: [Arduino Uno Board](Arduino-Uno-Board), [LED Basics](LED-Basics), [Current Limiting Resistor](Current-Limiting-Resistor), [Pushbutton Switch](Pushbutton-Switch).
