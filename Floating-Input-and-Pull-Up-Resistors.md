---
type: concept
up: "[[Concepts-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Pushbutton-Switch]]"
tags: [input, pullup, digital]
---

# Floating Input and Pull-Up Resistors

An Arduino digital pin set to `INPUT` is *high-impedance* — almost nothing connected to it internally. With nothing else driving the pin, its voltage is determined by stray electromagnetic noise from the environment, and `digitalRead()` returns essentially random HIGH/LOW values. The pin is **floating**. Every [Pushbutton Switch](Pushbutton-Switch) lab has to solve this.

## The curriculum's framing

From Lesson 2 troubleshooting Q&A:

> *Why does my button input behave inconsistently?* — Floating inputs; need for pull-up or pull-down resistors or `INPUT_PULLUP`.

## What "floating" feels like

```cpp
pinMode(2, INPUT);                  // no pull-up
Serial.println(digitalRead(2));     // sometimes HIGH, sometimes LOW
                                    // changes if you touch the wire
```

The reading isn't random — it's responding to power line noise, body capacitance, the temperature of the room. Useless as a signal.

## Pull-up: tie the pin to a known state

A **pull-up resistor** (typical 10 kΩ) wired from the input pin to +5V gives the pin a default HIGH state. The button, wired between the pin and GND, *pulls the pin LOW* when pressed:

```
  +5V ── 10 kΩ ──┬── Arduino D2
                 │
                 └── button ── GND
```

- Button open → pin sees 5V through 10 kΩ → reads HIGH.
- Button closed → pin shorted to GND through near-zero resistance → reads LOW.

The 10 kΩ keeps the current low while the button is closed (5V / 10 kΩ = 0.5 mA — negligible).

## Pull-down: the mirror image

Wire 10 kΩ from the pin to GND instead, and the button to +5V. Default LOW; press = HIGH. The Arduino convention is to use pull-ups (because it has built-in pull-ups), but pull-downs work and are common in other systems.

## INPUT_PULLUP: the built-in pull-up

The ATmega328P has a ~30 kΩ pull-up resistor available on every digital pin. Enable it with:

```cpp
pinMode(2, INPUT_PULLUP);
```

This eliminates the external 10 kΩ resistor. The Arduino curriculum's preferred wiring is:

```
  Arduino D2 ── button ── GND
```

…and the pull-up is internal. `digitalRead()` returns HIGH when not pressed, LOW when pressed — see [digitalRead with Pullup](digitalRead-with-Pullup).

## The inverted-logic gotcha

With either external or internal pull-ups, **pressed = LOW**. Students who write `if (digitalRead(BUTTON_PIN) == HIGH) { ... }` and assume "HIGH means pressed" get the opposite behavior. The two correct patterns:

```cpp
if (digitalRead(BUTTON_PIN) == LOW) { /* button is pressed */ }

// or
if (!digitalRead(BUTTON_PIN))       { /* button is pressed */ }
```

See also: [Pushbutton Switch](Pushbutton-Switch), [digitalRead with Pullup](digitalRead-with-Pullup), [pinMode Setup](pinMode-Setup), [Digital vs Analog](Digital-vs-Analog), [Source — Curriculum Plan](Source-Curriculum-Plan).
