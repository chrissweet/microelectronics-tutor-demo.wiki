---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
uses: "[[Pulse-Width-Modulation]]"
tags: [servo, motor, pwm, output]
---

# Servo Motor

A small geared motor with internal position feedback that holds an angle commanded by a PWM signal. The kit's SG90 is a 9 g hobby servo with ~180° of rotation. Lesson 3 introduces it as the first actuator.

## Why a servo is PWM-controlled

Hobby servos read **pulse width**, not duty cycle. Every ~20 ms (50 Hz), the servo expects a HIGH pulse between roughly 1 ms (full counter-clockwise, 0°) and 2 ms (full clockwise, 180°). 1.5 ms = centered (90°).

This is a special form of [Pulse-Width Modulation](Pulse-Width-Modulation) — the *width* matters, not the percentage. The Servo library handles the timing for you.

## Wiring

Three wires:

| Color (typical) | Function | Connect to |
| --- | --- | --- |
| Brown / black | GND | Arduino GND |
| Red | +V | Arduino 5V (for the SG90 specifically) |
| Orange / yellow | Signal | Any digital pin (PWM not required — the Servo library bit-bangs the timing) |

The SG90 is light enough to power from the Arduino's USB-derived 5V. Anything bigger draws inrush current that browns out the Uno; use a separate 5V supply with a common ground.

## Code (Servo library)

```cpp
#include <Servo.h>

Servo myServo;

void setup() {
  myServo.attach(9);   // signal wire on D9
}

void loop() {
  myServo.write(0);    // 0°
  delay(1000);
  myServo.write(90);   // 90°
  delay(1000);
  myServo.write(180);  // 180°
  delay(1000);
}
```

`Servo::write(angle)` takes 0–180. The library translates that to the right pulse width and refreshes it every 20 ms.

## Common errors

- **Jitter at the endpoints.** The SG90's internal pot is non-linear at the extremes. Use `write(5)` and `write(175)` rather than `0` and `180`.
- **Servo browns out the Arduino.** The USB-derived 5V rail dips when the servo draws current, sometimes resetting the Uno. Power the servo from an external supply, tie grounds together.
- **`analogWrite()` doesn't work.** A servo needs ~50 Hz pulses; `analogWrite()` runs at ~490 Hz on a Uno. Use the Servo library, not `analogWrite()`.

See also: [Pulse-Width Modulation](Pulse-Width-Modulation), [analogWrite for PWM](analogWrite-for-PWM), [Arduino Uno Board](Arduino-Uno-Board), [Source — Curriculum Plan](Source-Curriculum-Plan).
