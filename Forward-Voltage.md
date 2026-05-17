---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[LED-Basics]]"
tags: [diode, led, voltage]
---

# Forward Voltage

The minimum voltage at which a diode (or LED) begins to conduct, and the roughly fixed voltage it drops across itself once conducting. Forward voltage is the single concept that explains:

- Why an LED needs a [Current Limiting Resistor](Current-Limiting-Resistor),
- Why different colors are differently bright through the same resistor,
- And the demo's diagnostic-question payoff.

## The diode I-V curve

```
  I (current)
  ▲
  │            ╱
  │           ╱
  │          │
  │          │ ← above V_f, current rises near-vertically
  │          │
  │       ───┘
  │   ───╱
  │──╱
  └──────────────▶ V (voltage)
       V_f
```

- Below V_f the diode is essentially open (almost no current).
- Above V_f the slope is nearly vertical: tiny voltage increases cause large current increases.

Because that slope is so steep, **you can't safely connect an LED directly to a voltage source above its V_f**. The current is set by the rest of the circuit (lead resistance, source impedance) rather than by anything you control — which means: ~hundreds of mA, instant burnout.

## V_f depends on the semiconductor's bandgap, which depends on color

Roughly:

| Color | Typical V_f |
| --- | --- |
| Infrared | 1.2 V |
| Red | 1.8 – 2.1 V |
| Yellow | 2.0 – 2.2 V |
| Green | 2.0 – 2.4 V |
| Blue | 2.8 – 3.4 V |
| White | 2.8 – 3.4 V |

Higher-energy photons (blue, white) require a larger bandgap, which means higher V_f. This is why blue LEDs were invented decades after red — it took the 2014 Nobel Prize work on GaN to make blue LEDs practical.

## The math the demo lives on

For a series resistor sized to a target current:

$$ R = \frac{V_{supply} - V_f}{I_{target}} $$

On a 5V Arduino pin with a target of 20 mA:

- **Red LED, V_f = 2.0V:** R = (5 − 2) / 0.020 = 150 Ω. The kit's 220 Ω gives ~13 mA — safe, slightly dim.
- **Blue LED, V_f = 3.0V:** R = (5 − 3) / 0.020 = 100 Ω. The kit's 220 Ω gives ~9 mA — *visibly* dimmer than the red, because the headroom shrank.

That last row is the demo's diagnostic question: *"If you'd used a blue LED instead of a red one, would 220 Ω still be the right resistor?"* The Video 2 student should be able to derive: 220 Ω is still safe, but no longer maximum brightness — for the same brightness, you'd want a smaller resistor.

## In an RGB LED

Each color die has its own V_f, so each color leg gets its **own** current-limiting resistor. A single resistor on the common pin would let the lowest-V_f color (red) hog the current and the blue/green would barely glow. See [RGB LED](RGB-LED).

See also: [LED Basics](LED-Basics), [Current Limiting Resistor](Current-Limiting-Resistor), [RGB LED](RGB-LED), [Source — Curriculum Plan](Source-Curriculum-Plan).
