---
type: concept
up: "[[Code-Patterns-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
extends: "[[Arduino-Sketch-Structure]]"
tags: [arduino, blink, lesson-1]
---

# Blink Pattern

The "hello world" of microcontrollers — drive a digital pin HIGH for some interval, LOW for some interval, forever. The Lesson 1 lab in the SCALE curriculum has every student complete the canonical Blink sketch with the Uno's on-board LED on pin 13.

## The canonical sketch

```cpp
const int LED_PIN = 13;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  digitalWrite(LED_PIN, LOW);
  delay(500);
}
```

This is the file the Lesson 1 assessment questions are asking about:

| Question | Answer in this sketch |
| --- | --- |
| What is the first line of code in the Blink program? | `const int LED_PIN = 13;` (or `void setup() {` in the IDE's stock example, which has no constant) |
| What is the code to change the blink speed of the LED? | Change the `delay(500)` values — smaller = faster |

## Using the on-board LED, no wiring

The Uno has an LED already wired to pin 13 through an on-board resistor. The sketch above blinks it with no external components. Good first sanity check that:

- The IDE is installed and configured.
- The right board and port are selected.
- The upload toolchain works.

## Adding an external LED

Standard wiring:

```
Arduino D13 ── 220 Ω ── ▶|── GND
                          LED (anode = long leg toward 220 Ω)
```

The same sketch drives both the on-board LED and the external LED in parallel — they'll blink together. See [LED Basics](LED-Basics).

## Variants the lab asks for

- **Faster blink:** `delay(100)` → ~5 Hz blink.
- **Two LEDs alternating:** drive two pins, toggle one HIGH while the other goes LOW.
- **Variable brightness instead of blink:** use a PWM-capable pin and [analogWrite for PWM](analogWrite-for-PWM) with values 0–255 in a loop.

## What this pattern teaches

- The `setup()` / `loop()` cycle (see [Arduino Sketch Structure](Arduino-Sketch-Structure)).
- `pinMode(OUTPUT)` before `digitalWrite()` (see [pinMode Setup](pinMode-Setup)).
- That `delay()` is blocking — useful for first exposure, limiting later.

See also: [Arduino Sketch Structure](Arduino-Sketch-Structure), [LED Basics](LED-Basics), [pinMode Setup](pinMode-Setup), [analogWrite for PWM](analogWrite-for-PWM), [Serial Monitor Debugging](Serial-Monitor-Debugging), [Source — Curriculum Plan](Source-Curriculum-Plan).
