---
type: concept
up: "[[Code-Patterns-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Arduino-Sketch-Structure]]"
tags: [debugging, serial, arduino]
---

# Serial Monitor Debugging

The first and most important debugging tool in the Arduino IDE. `Serial.print()` lets the sketch send text to the host computer over the USB cable; the IDE's **Serial Monitor** displays it. The curriculum lists "Use the Serial Monitor. Printing values and messages is one of the most effective debugging tools" among its core Lesson 3 learner notes.

## The pattern

```cpp
void setup() {
  Serial.begin(9600);     // baud rate must match the Serial Monitor
}

void loop() {
  int reading = analogRead(A0);
  Serial.print("LDR = ");
  Serial.println(reading);
  delay(200);
}
```

Then in the IDE: **Tools → Serial Monitor** (or Ctrl-Shift-M), set the baud rate dropdown to **9600** to match `Serial.begin(9600)`. Garbage characters mean the baud rates don't match — that's the #1 setup error.

## Functions you'll use

| Function | Behavior |
| --- | --- |
| `Serial.begin(rate)` | Start serial at the given baud (9600 is the curriculum default; 115200 is the common faster option). Call once in `setup()`. |
| `Serial.print(x)` | Print `x` (string, number, char) without a newline. |
| `Serial.println(x)` | Same, with a `\n` at the end. |
| `Serial.println()` | Just a blank newline. |
| `Serial.available()` | Number of bytes waiting from the host. |
| `Serial.read()` | Pull one byte from the host. |

## Debugging idioms the labs lean on

### Sanity-check a sensor read

```cpp
int reading = analogRead(A0);
Serial.print("A0 raw = ");
Serial.println(reading);
```

If `reading` is stuck near 0 or 1023, the wiring is wrong (no voltage divider, or one end of the divider isn't connected to power/ground). See [Photoresistor](Photoresistor).

### Confirm a button is being pressed

```cpp
if (digitalRead(BUTTON_PIN) == LOW) {
  Serial.println("button pressed");
}
```

Add this *before* the LED/output line. If the message prints but the LED doesn't change, the bug is downstream of the read. If the message doesn't print, the bug is wiring or `INPUT_PULLUP`. See [digitalRead with Pullup](digitalRead-with-Pullup).

### Verify control flow

Sprinkle short labels in branches:

```cpp
if (mode == 1) {
  Serial.println("entering mode 1");
  // ...
}
```

This is the curriculum-level equivalent of a debugger breakpoint.

## Gotchas

- **D0 and D1 are also Serial RX/TX.** If you wire components to D0 or D1 while using `Serial`, the components and the USB-to-serial chip fight. Reserve D0/D1 unless you really need them.
- **`Serial.begin()` in `setup()`, not `loop()`.** Calling it every loop iteration reinitializes the UART and drops data.
- **`Serial.print()` blocks** when the buffer fills. In time-sensitive loops, print sparingly or print only on state changes.

See also: [Arduino Sketch Structure](Arduino-Sketch-Structure), [Photoresistor](Photoresistor), [digitalRead with Pullup](digitalRead-with-Pullup), [pinMode Setup](pinMode-Setup), [Source — Curriculum Plan](Source-Curriculum-Plan).
