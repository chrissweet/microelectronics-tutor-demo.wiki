---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
tags: [pwm, analog, duty-cycle]
---

# Pulse-Width Modulation

PWM is how a microcontroller fakes an analog output using only digital HIGH/LOW levels. By switching a pin between HIGH and LOW very fast, and varying the *fraction of time* spent HIGH (the **duty cycle**), the average voltage at the pin slides between 0V and the supply rail. Slow loads — LEDs and your eyes, motors and their inertia — see the average.

Lesson 3 is named "Pulse-Width Modulation" precisely because so much of the curriculum's behavior depends on it.

## Duty cycle

```
Duty cycle = (time HIGH per period) ÷ (period)
```

| Duty cycle | Average voltage on 5V rail | Looks like |
| --- | --- | --- |
| 0 % | 0 V | LED off |
| 25 % | 1.25 V | dim |
| 50 % | 2.5 V | half-bright |
| 75 % | 3.75 V | bright |
| 100 % | 5 V | full |

On the Arduino Uno, `analogWrite(pin, value)` takes a 0–255 duty value (0 = always LOW, 255 = always HIGH, 128 ≈ 50 %). See [analogWrite for PWM](analogWrite-for-PWM).

## Which Uno pins can PWM

Only six: **D3, D5, D6, D9, D10, D11**. They're marked with a `~` on the silkscreen. `analogWrite()` on any other pin just falls through to a digital write — the LED will be either on or off, never dim. This is one of the curriculum's most common bugs:

> *Why isn't my RGB LED showing the correct color?* — Incorrect pin order, common anode vs. common cathode, **PWM pin usage**.

If a color channel is on D7 (no PWM), it's stuck at on/off and the mixed color won't reach the desired shade.

## PWM frequency on the Uno

- D5, D6 → ~980 Hz
- D3, D9, D10, D11 → ~490 Hz

Fast enough that the human eye sees a steady average brightness on LEDs (the flicker fusion threshold is ~60 Hz).

## PWM ≠ servo control

Servos also use a kind of PWM, but they want **specific pulse widths at 50 Hz**, not duty cycles at 490 Hz. `analogWrite()` will *not* control a servo; use the Servo library. See [Servo Motor](Servo-Motor).

## What PWM does well, and what it doesn't

- ✓ Dim LEDs, mix colors on an [RGB LED](RGB-LED).
- ✓ Speed control on simple DC motors (with a driver chip — the Uno can't supply motor current directly).
- ✗ Drive analog inputs of other chips that expect a true smooth voltage. Add an RC low-pass filter or use a real DAC.
- ✗ Audio sample playback at high quality. Use a dedicated audio chip for anything beyond simple tones.

See also: [analogWrite for PWM](analogWrite-for-PWM), [Digital vs Analog](Digital-vs-Analog), [RGB LED](RGB-LED), [Servo Motor](Servo-Motor), [Arduino Uno Board](Arduino-Uno-Board), [Source — Curriculum Plan](Source-Curriculum-Plan).
