---
type: concept
up: "[[Code-Patterns-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
implements: "[[Pulse-Width-Modulation]]"
tags: [arduino, pwm, analogWrite]
---

# analogWrite for PWM

`analogWrite(pin, value)` is the Arduino API for [Pulse-Width Modulation](Pulse-Width-Modulation). Despite the name, it doesn't produce a true analog voltage — it switches the pin between HIGH and LOW fast enough that slow loads see the average. Used for dimming LEDs, mixing RGB colors, controlling motor speed.

## Signature

```cpp
analogWrite(pin, value);
```

- `pin` — must be a PWM-capable pin: **D3, D5, D6, D9, D10, D11** on the Uno (marked `~`).
- `value` — duty cycle, 0–255:
  - 0 = always LOW (0 % duty, 0 V average)
  - 128 ≈ 50 % duty (≈ 2.5 V average)
  - 255 = always HIGH (100 % duty, 5 V average)

You do **not** call `pinMode(pin, OUTPUT)` before `analogWrite()` strictly — `analogWrite()` configures the pin internally — but the curriculum convention is to set it anyway.

## Examples

### Fade an LED

```cpp
const int LED_PIN = 9;  // must be a ~ pin

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  for (int v = 0; v <= 255; v++) {
    analogWrite(LED_PIN, v);
    delay(10);
  }
  for (int v = 255; v >= 0; v--) {
    analogWrite(LED_PIN, v);
    delay(10);
  }
}
```

### Mix an RGB LED color

```cpp
const int R_PIN = 9;
const int G_PIN = 10;
const int B_PIN = 11;

void setup() {
  pinMode(R_PIN, OUTPUT);
  pinMode(G_PIN, OUTPUT);
  pinMode(B_PIN, OUTPUT);
}

void loop() {
  analogWrite(R_PIN, 255);   // red full
  analogWrite(G_PIN, 0);     // green off
  analogWrite(B_PIN, 128);   // blue half → magenta
  delay(1000);
}
```

(For a **common-anode** [RGB LED](RGB-LED), invert: `analogWrite(R_PIN, 0)` is red full bright.)

## The Lesson 2 bug this fixes — and causes

The instructor troubleshooting Q&A says:

> *Why isn't my RGB LED showing the correct color?* — Incorrect pin order, common anode vs. common cathode, **PWM pin usage**.

If a color leg is on D7 or D8 (no `~`), `analogWrite()` falls back to `digitalWrite()` semantics:

- value < 128 → LOW (color off)
- value ≥ 128 → HIGH (color full on)

So you get binary colors instead of a smooth mix. Move the wire to a `~` pin to fix it.

## Frequency

- D5, D6 → ~980 Hz PWM
- D3, D9, D10, D11 → ~490 Hz PWM

Both far above the eye's flicker fusion threshold, so LEDs look steady.

## What `analogWrite()` is not

- Not a true analog voltage. Add an RC low-pass filter or use a DAC if you need that.
- Not for servos (they want specific pulse widths at 50 Hz; use the Servo library — see [Servo Motor](Servo-Motor)).
- Not the same as `analogRead()`. `analogRead()` reads voltage from an analog input (A0–A5). The two are unrelated despite the matching name.

See also: [Pulse-Width Modulation](Pulse-Width-Modulation), [Digital vs Analog](Digital-vs-Analog), [RGB LED](RGB-LED), [LED Basics](LED-Basics), [pinMode Setup](pinMode-Setup), [Servo Motor](Servo-Motor), [Source — Curriculum Plan](Source-Curriculum-Plan).
