---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[RGB-LED]]"
tags: [rgb, led, polarity]
---

# Common Anode vs Common Cathode

Multi-die LED packages (most often a 4-leg [RGB LED](RGB-LED)) share one pin between all three colors. Which pin — anode or cathode — is shared determines whether you turn a color *on* by driving the channel HIGH or LOW. Getting this backwards is the #1 cause of "my RGB LED isn't showing the right color" in Lesson 2.

## Two wirings

**Common cathode** — the three anodes are separate, the cathode is shared:

```
  R-anode ──[R]── D9
  G-anode ──[R]── D10              common cathode ── GND
  B-anode ──[R]── D11
```

Drive a channel HIGH (or PWM 0–255) → that color lights up. `analogWrite(pin, 0)` = off, `255` = full bright. **Logic is intuitive.**

**Common anode** — the three cathodes are separate, the anode is shared:

```
  R-cathode ──[R]── D9
  G-cathode ──[R]── D10            common anode ── +5V
  B-cathode ──[R]── D11
```

Drive a channel LOW → that color lights up. `analogWrite(pin, 0)` = full bright, `255` = off. **Logic is inverted** and trips students up.

## How to tell which you have

- **Longest leg is the common pin** in both wirings.
- The ELEGOO Super Starter Kit's RGB LED is **common cathode** on most kit revisions, but verify with the kit's component sheet.
- Two-multimeter test: probe between the long leg and each shorter leg with the multimeter in diode mode.
  - If the LED lights when the *red probe* is on the long leg → common cathode (red probe = anode = +).
  - If the LED lights when the *black probe* is on the long leg → common anode.

## The curriculum's prompt

From Lesson 2 troubleshooting Q&A:

> *Why isn't my RGB LED showing the correct color?* — Incorrect pin order, **common anode vs. common cathode**, PWM pin usage.

In the demo's Scenario 2, after a student says their RGB LED is the wrong color, this is the first page the tutor surfaces. If the student's code reads `analogWrite(redPin, 255)` and the LED is dark, the package is almost certainly common anode and the values need to be inverted.

## Quick fix

If you've wired and coded for one polarity and have the opposite part, you don't have to rewire — just invert the values in code:

```cpp
// Was: common cathode
analogWrite(redPin, brightness);

// Now: common anode — invert
analogWrite(redPin, 255 - brightness);
```

See also: [RGB LED](RGB-LED), [LED Basics](LED-Basics), [Pulse-Width Modulation](Pulse-Width-Modulation), [analogWrite for PWM](analogWrite-for-PWM), [Source — Curriculum Plan](Source-Curriculum-Plan).
