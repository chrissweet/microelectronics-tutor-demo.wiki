---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
requires: "[[Current-Limiting-Resistor]]"
related: "[[Forward-Voltage]]"
tags: [led, output, polarity]
---

# LED Basics

A light-emitting diode is a one-way semiconductor that turns electrical current into light. It is *polarity-sensitive* (only conducts one way), has a *forward voltage drop* that depends on color, and **will burn out without a current-limiting resistor** in series.

## Polarity

The Lesson 1 assessment asks: *"How is the polarity of an LED marked?"* Two markings agree:

- **Longer leg = anode (+)** — connects toward the positive supply (e.g., an Arduino digital output pin set HIGH).
- **Shorter leg + flat side of the plastic dome = cathode (−)** — connects toward ground.

Reverse-bias an LED and it just stays dark. (Reverse-bias it past its rated reverse voltage and it dies, but the 5V rail is well below that for typical kit LEDs.)

## The forward voltage drop

When forward-biased and lit, an LED drops a roughly fixed voltage across itself — its **forward voltage**. The remainder of the supply has to be dropped somewhere else, or the LED draws unsafe current. See [Forward Voltage](Forward-Voltage).

Approximate forward voltages from the kit:

| Color | V_f (typical) |
| --- | --- |
| Red | ~2.0 V |
| Yellow | ~2.1 V |
| Green | ~2.2 V |
| Blue | ~3.0 V |
| White | ~3.2 V |

Higher-voltage colors (blue, white) leave *less* headroom on a 5V rail, so they need *smaller* current-limiting resistors to hit the same target current — counterintuitive but it's the whole demo's diagnostic question.

## The required resistor

Every LED in this kit is wired with a series [Current Limiting Resistor](Current-Limiting-Resistor). The curriculum's Lesson 1 assessment asks **"Why is it important to put a resistor in series with an LED?"** — the demo's centerpiece question. Short answer: without it, the LED draws whatever current the source can supply, well past the LED's rated current (~20 mA), and burns out almost instantly.

## Wiring on the breadboard

```
Arduino D-pin ── 220Ω ──▶|── GND
                         LED
```

Order doesn't matter electrically — resistor on either side of the LED is fine — but most lab guides put the resistor on the anode side because it groups visually with the signal source.

Drive the pin HIGH (5V) in code to turn the LED on; LOW to turn it off. For variable brightness, use [analogWrite for PWM](analogWrite-for-PWM) on a PWM-capable pin (D3/5/6/9/10/11).

See also: [Current Limiting Resistor](Current-Limiting-Resistor), [Forward Voltage](Forward-Voltage), [RGB LED](RGB-LED), [Blink Pattern](Blink-Pattern), [analogWrite for PWM](analogWrite-for-PWM), [Arduino Uno Board](Arduino-Uno-Board), [Source — Curriculum Plan](Source-Curriculum-Plan).
