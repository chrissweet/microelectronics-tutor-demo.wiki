---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
requires: "[[Floating-Input-and-Pull-Up-Resistors]]"
tags: [input, button, digital]
---

# Pushbutton Switch

A momentary tactile switch — closes a circuit while held, opens when released. The kit ships five small four-pin buttons. The Lesson 2 lab uses one as a digital input to the Arduino, which is where most students hit their first "intermittent input" bug.

## The four pins

A tactile button has four pins arranged as two pairs:

```
  1 ──┬── 2
       (switch)
  3 ──┴── 4
```

Pins **1 and 3** are connected to each other always; **2 and 4** are connected to each other always. Pressing the button bridges 1–3 to 2–4. The trap: students often plug the button across pins that are *already connected* and the press changes nothing.

Diagonal pins (1 and 4, or 2 and 3) are reliably "open until pressed, closed when pressed."

## The wiring problem the curriculum warns about

From Lesson 2 troubleshooting Q&A:

> *Why does my button input behave inconsistently?* — Floating inputs; need for pull-up or pull-down resistors or `INPUT_PULLUP`.

A pushbutton alone gives the Arduino input pin **no defined voltage when the button is open**. The pin floats and reads random HIGH/LOW values from electrical noise. The fix is either:

1. **External pull-up or pull-down resistor** — a 10 kΩ resistor wired to either 5V (pull-up) or GND (pull-down).
2. **Built-in pull-up** — set `pinMode(pin, INPUT_PULLUP)` and skip the external resistor. The Arduino enables an internal ~30 kΩ resistor to 5V. This is the curriculum's preferred approach.

Full background in [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors).

## Standard wiring with INPUT_PULLUP

```
  +5V ── (internal 30 kΩ pull-up) ── Arduino D2 ── button ── GND
```

`pinMode(2, INPUT_PULLUP)`, then `digitalRead(2)` reads:

- **HIGH** when the button is *not* pressed (pulled up to 5V).
- **LOW** when the button is pressed (shorted to GND).

The logic is inverted from naive intuition — this is the second thing students miss.

## Reading the button

```cpp
const int BUTTON_PIN = 2;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    Serial.println("pressed");
  }
  delay(50);
}
```

See [digitalRead with Pullup](digitalRead-with-Pullup) for the canonical pattern.

## Debounce

Mechanical buttons "bounce" — closing once mechanically produces multiple HIGH-LOW transitions over a few milliseconds. A simple `delay(50)` after a state change is the curriculum-level debounce; for production, software debouncing or a small capacitor across the contacts is standard.

See also: [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors), [digitalRead with Pullup](digitalRead-with-Pullup), [pinMode Setup](pinMode-Setup), [Digital vs Analog](Digital-vs-Analog), [Source — Curriculum Plan](Source-Curriculum-Plan).
