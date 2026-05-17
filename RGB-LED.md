---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
extends: "[[LED-Basics]]"
requires: "[[Common-Anode-vs-Common-Cathode]]"
uses: "[[Pulse-Width-Modulation]]"
tags: [led, rgb, output, pwm]
---

# RGB LED

A single 4-lead LED package containing three colored dies (red, green, blue) that share a common pin. By varying the brightness of each channel via PWM, the package produces any color through additive mixing. This is the centerpiece component of Lesson 2.

## The four leads

- **Common pin** — either anode (+) or cathode (−). The longest leg.
- Three color pins — red, green, blue. Order *is* the curriculum's #1 student mistake.

Identifying the common lead: it's longer than the others. The three color legs are typically arranged red, common, green, blue (with the common as the longest in the middle-second position) — but **check the datasheet for the specific package**, and remember the curriculum's instructor warning:

> *Why isn't my RGB LED showing the correct color?* — Incorrect pin order, common anode vs. common cathode, PWM pin usage.

## Common anode vs common cathode

The ELEGOO kit's RGB LED is **common cathode** on most kit revisions: the long leg goes to GND, and you write each color channel HIGH (or PWM 0–255) to turn that color on. If it's common anode, the long leg goes to 5V and the logic inverts — write LOW to turn on, write HIGH to turn off, and `analogWrite(255)` means *off*.

See [Common Anode vs Common Cathode](Common-Anode-vs-Common-Cathode) for the diagnostic — when a student writes `analogWrite(redPin, 255)` and gets darkness, the package is almost certainly common anode.

## Wiring

Each of the three color pins gets its own series [Current Limiting Resistor](Current-Limiting-Resistor) (220Ω is fine), because each color has a different [Forward Voltage](Forward-Voltage) and would otherwise hog the current.

```
Arduino D9  ── 220Ω ──▶|──┐
Arduino D10 ── 220Ω ──▶|──┼── GND   (common cathode)
Arduino D11 ── 220Ω ──▶|──┘
```

The color pins go to **PWM-capable digital pins** (D3, D5, D6, D9, D10, D11 on the Uno). If you wire to a non-PWM pin, `analogWrite()` only produces on/off — no mixing. See [Pulse-Width Modulation](Pulse-Width-Modulation) and [analogWrite for PWM](analogWrite-for-PWM).

## Producing a color

```cpp
void setup() {
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(11, OUTPUT);
}

void loop() {
  analogWrite(9, 255);   // red full
  analogWrite(10, 0);    // green off
  analogWrite(11, 128);  // blue half  → magenta
  delay(1000);
}
```

(For a common-anode part, invert: `analogWrite(9, 0)` is red full.)

## The diagnostic chain (Lesson 2 troubleshooting Q&A)

When a student says *"my RGB LED isn't showing the right color"*, walk the chain in order:

1. **Is the common pin polarity correct?** → [Common Anode vs Common Cathode](Common-Anode-vs-Common-Cathode)
2. **Are the three color pins on PWM-capable outputs (marked ~)?** → [Pulse-Width Modulation](Pulse-Width-Modulation) via [analogWrite for PWM](analogWrite-for-PWM)
3. **Is `pinMode(..., OUTPUT)` set for all three?** → [pinMode Setup](pinMode-Setup)
4. **Is each channel current-limited?** → [Current Limiting Resistor](Current-Limiting-Resistor)

This chain *is* Scenario 2 of the demo.

See also: [LED Basics](LED-Basics), [Common Anode vs Common Cathode](Common-Anode-vs-Common-Cathode), [Pulse-Width Modulation](Pulse-Width-Modulation), [analogWrite for PWM](analogWrite-for-PWM), [Current Limiting Resistor](Current-Limiting-Resistor), [Forward Voltage](Forward-Voltage), [pinMode Setup](pinMode-Setup), [Source — Curriculum Plan](Source-Curriculum-Plan).
