---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
tags: [digital, analog, signals]
---

# Digital vs Analog

The first electrical distinction a student in this curriculum needs to internalize. On the Arduino Uno, a pin's electrical reality is always a continuous voltage between 0V and 5V — but how the firmware *interprets* that voltage is what makes it digital or analog.

## Digital — two states

A digital signal is treated as **HIGH or LOW**. The Arduino's input threshold is roughly:

- < 1.5V → LOW (logical 0)
- \> 3.0V → HIGH (logical 1)
- between → undefined (the "floating input" problem — see [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors)).

Digital I/O functions:

- `digitalWrite(pin, HIGH)` / `digitalWrite(pin, LOW)` — drive the pin to 5V or 0V.
- `digitalRead(pin)` — returns `HIGH` or `LOW`.

Used for: LEDs, [Pushbutton Switch](Pushbutton-Switch), [Active Buzzer](Active-Buzzer), simple on/off control.

## Analog — continuous range

An analog signal is a continuous voltage representing a continuous quantity (light level, temperature, knob position).

The Arduino Uno has:

- **Analog input** (A0–A5): `analogRead(pin)` returns 0–1023 (10-bit) representing 0V to 5V. Used for [Photoresistor](Photoresistor), potentiometer, thermistor.
- **No true analog output** on the Uno. `analogWrite()` actually produces [Pulse-Width Modulation](Pulse-Width-Modulation) — see [analogWrite for PWM](analogWrite-for-PWM). For a real analog output you'd need a DAC.

## Why this matters for debugging

When a student says "the LED is sort of dim instead of on or off", they've usually:

- Wired a digital signal into a pin that's running in PWM mode, or
- Read an analog sensor with `digitalRead()` and gotten a meaningless boolean, or
- Set up a button without a pull-up so the input is floating (analog-ish noise the firmware interprets as random digital).

Diagnosing usually comes back to: *is this signal supposed to be two-state, or a range? And is the code reading/writing it accordingly?*

See also: [Pulse-Width Modulation](Pulse-Width-Modulation), [pinMode Setup](pinMode-Setup), [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors), [Photoresistor](Photoresistor), [analogWrite for PWM](analogWrite-for-PWM), [Source — Curriculum Plan](Source-Curriculum-Plan).
