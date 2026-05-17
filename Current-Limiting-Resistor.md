---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
explains: "[[Forward-Voltage]]"
related: "[[LED-Basics]]"
tags: [resistor, led, ohms-law]
---

# Current Limiting Resistor

A resistor placed in series with an LED to bound the current to a safe value. The Lesson 1 assessment asks **"Why is it important to put a resistor in series with an LED?"** — this is the answer.

## The problem

An LED has a roughly fixed [Forward Voltage](Forward-Voltage) drop when lit (~2.0 V for red, ~3.0 V for blue). Once V_f is reached, an LED's I-V curve is nearly vertical: a small voltage increase produces a huge current increase. With nothing else in series, an LED across 5V draws whatever current the source can deliver — well past the LED's ~20 mA rating — and dies in fractions of a second.

A resistor in series *adds a controlled voltage drop proportional to current* (Ohm's law: V = IR). It absorbs the difference between the supply and V_f and pins the current at a safe value.

## Sizing the resistor (Ohm's law)

$$ R = \frac{V_{supply} - V_f}{I_{target}} $$

For an Arduino driving a standard kit LED:

| LED color | V_f | (5V − V_f) | At I = 20 mA, R = | Closest in kit |
| --- | --- | --- | --- | --- |
| Red | 2.0 V | 3.0 V | 150 Ω | **220 Ω** (safe) |
| Yellow | 2.1 V | 2.9 V | 145 Ω | **220 Ω** |
| Green | 2.2 V | 2.8 V | 140 Ω | **220 Ω** |
| Blue | 3.0 V | 2.0 V | 100 Ω | 220 Ω → ~9 mA |
| White | 3.2 V | 1.8 V | 90 Ω | 220 Ω → ~8 mA |

The kit ships with 220 Ω resistors as the canonical LED limiter — it errs on the safe side (slightly dimmer than rated current) and works across all colors.

## The diagnostic question (demo payoff)

> *"If you'd used a blue LED instead of a red one, would 220 Ω still be the right resistor? Why or why not?"*

Right answer: 220 Ω is still *safe* (it gives ~9 mA), but it's no longer near the LED's rated 20 mA, so the blue LED will look noticeably dimmer than a red one driven through the same resistor. If you want the same brightness, you need a smaller resistor — around 100 Ω — because the larger V_f leaves less headroom for the resistor to drop.

This is the demo's payoff: a student who understands the formula can reason through the swap. A student who copied a working circuit cannot.

## Wiring

In series with the LED, on either the anode or cathode side. Convention puts it on the anode (Arduino-pin side) so the resistor is "guarding" the pin.

## Why each color of an RGB LED needs its own

A common-cathode RGB LED has three forward voltages (one per color die). If you put *one* resistor on the common pin, the color with the lowest V_f hogs the current. Each color leg needs its own resistor; this is the curriculum's standard wiring. See [RGB LED](RGB-LED).

See also: [LED Basics](LED-Basics), [Forward Voltage](Forward-Voltage), [RGB LED](RGB-LED), [Source — Curriculum Plan](Source-Curriculum-Plan).
