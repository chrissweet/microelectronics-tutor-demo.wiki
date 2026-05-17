---
type: concept
up: "[[Code-Patterns-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[pinMode-Setup]]"
tags: [arduino, sketch, setup, loop]
---

# Arduino Sketch Structure

Every Arduino sketch has exactly two required functions: `setup()`, which the runtime calls once at boot, and `loop()`, which the runtime calls over and over until the board is powered off. This skeleton is the answer to the Lesson 1 assessment question "What is the first line of code in the Blink program?" — it's `void setup() {`.

## The skeleton

```cpp
// 1. Declarations: pin numbers, library imports, globals
const int LED_PIN = 13;

// 2. setup() runs once at power-up or reset
void setup() {
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

// 3. loop() runs forever, called back-to-back after setup() returns
void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(500);
  digitalWrite(LED_PIN, LOW);
  delay(500);
}
```

## What goes where

| Section | Examples |
| --- | --- |
| Top of file | `#include <Servo.h>`, `const int PIN = 9;`, global variables (state across `loop()` calls) |
| `setup()` | `pinMode()`, `Serial.begin()`, `myServo.attach()`, one-time initialization |
| `loop()` | Read sensors, decide, drive outputs, `delay()` if pacing matters |

## Why `setup()` is required even for trivial sketches

The Arduino core's `main()` looks essentially like:

```cpp
int main() {
  init();          // configure clocks, timers
  setup();         // YOUR one-time code
  for (;;) {
    loop();        // YOUR repeated code
    serialEventRun();
  }
  return 0;
}
```

If `setup()` is missing, the sketch doesn't link. If `loop()` is empty, the board just sits there after setup — that's a useful pattern for "configure once, do nothing else" sketches, but most labs have something happening in `loop()`.

## Constants and pin assignments

Use named constants for pin numbers. The curriculum's troubleshooting Q&A flags "incorrect pin assignments" as a top reason code compiles but misbehaves:

```cpp
// Good — change in one place
const int RED_PIN   = 9;
const int GREEN_PIN = 10;
const int BLUE_PIN  = 11;

// Bad — sprinkled magic numbers
digitalWrite(9, HIGH);
analogWrite(10, 128);
```

## Blocking with `delay()`

`delay(milliseconds)` halts the sketch. While `delay()` is running, the Arduino can't respond to a button press or update an output. For the SCALE labs this is acceptable; for any sketch with multiple concurrent timings, the standard upgrade is the `millis()`-based non-blocking pattern.

See also: [Blink Pattern](Blink-Pattern), [pinMode Setup](pinMode-Setup), [Serial Monitor Debugging](Serial-Monitor-Debugging), [analogWrite for PWM](analogWrite-for-PWM), [digitalRead with Pullup](digitalRead-with-Pullup), [Source — Curriculum Plan](Source-Curriculum-Plan).
