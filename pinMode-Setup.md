---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Arduino-Sketch-Structure]]"
tags: [pinMode, setup, arduino]
---

# pinMode Setup

`pinMode(pin, mode)` configures an Arduino pin's direction (input or output) and, optionally, its internal pull-up. The curriculum's Lesson 2 troubleshooting list calls out **missing `pinMode()`** as one of the top reasons a sketch compiles cleanly but does nothing visible.

## The function

```cpp
pinMode(pin, mode);
```

`mode` is one of:

| Mode | Behavior |
| --- | --- |
| `OUTPUT` | Pin drives current — sources or sinks up to ~20 mA, used for LEDs, buzzers, signal lines. |
| `INPUT` | Pin reads voltage — high impedance, requires an external pull-up or pull-down to avoid floating. |
| `INPUT_PULLUP` | Pin reads voltage with the ATmega328P's internal ~30 kΩ pull-up to 5V enabled. The simplest button wiring. |

## Where to put it

In `setup()`, once per pin, before `loop()` starts using the pin:

```cpp
const int LED_PIN = 13;
const int BUTTON_PIN = 2;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  Serial.begin(9600);
}
```

You *can* call `pinMode()` inside `loop()` to change a pin's direction at runtime, and a few advanced patterns do this — but for the SCALE labs, once-in-`setup()` is the rule.

## The bug from the troubleshooting Q&A

> *Why does my code compile but not behave correctly?* — Logic errors, incorrect pin assignments, **missing `pinMode()` statements**.

A pin without `pinMode(..., OUTPUT)` defaults to `INPUT`. `digitalWrite(pin, HIGH)` on an input pin doesn't drive the line — it enables the (weak) pull-up resistor. The LED sees ~5V through 30 kΩ → about 150 µA → barely visible glow that the student misreads as "not working" rather than "wrong direction." This is one of the trickiest because there's *no error* — the sketch runs, the LED is just dim.

Always check `pinMode()` first when an output appears dead.

## Common mistakes

- **Forgot it entirely.** Defaults to `INPUT`. `digitalWrite()` doesn't visibly fail; it just doesn't drive the pin.
- **Wrong direction.** `pinMode(2, OUTPUT)` for a button is harmless until you also `digitalWrite(2, HIGH)` and short the button-side 5V to GND through the press.
- **Mismatched constants.** `pinMode(LED_PIN, OUTPUT)` then `digitalWrite(13, HIGH)` works only if `LED_PIN == 13`. Use named constants consistently — see [Arduino Sketch Structure](Arduino-Sketch-Structure).
- **Per-channel on an RGB LED.** Each of the three color pins needs its own `pinMode(..., OUTPUT)` line; missing one channel produces the wrong color and looks like an [RGB LED](RGB-LED) wiring bug.

See also: [Arduino Sketch Structure](Arduino-Sketch-Structure), [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors), [digitalRead with Pullup](digitalRead-with-Pullup), [RGB LED](RGB-LED), [Source — Curriculum Plan](Source-Curriculum-Plan).
