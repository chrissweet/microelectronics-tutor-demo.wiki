---
type: concept
up: "[[Code-Patterns-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
implements: "[[Floating-Input-and-Pull-Up-Resistors]]"
tags: [arduino, digitalRead, button, pullup]
---

# digitalRead with Pullup

The canonical Arduino pattern for reading a [Pushbutton Switch](Pushbutton-Switch) without an external pull-up or pull-down resistor. The Arduino's internal pull-up takes care of the [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors) problem; the sketch just has to remember that **pressed = LOW**.

## The pattern

Wiring:

```
  Arduino D2 ── button ── GND
```

(One side of the button to D2, the other to GND. No external resistor.)

Code:

```cpp
const int BUTTON_PIN = 2;
const int LED_PIN = 13;

void setup() {
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  pinMode(LED_PIN, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  if (digitalRead(BUTTON_PIN) == LOW) {
    // Button is pressed
    digitalWrite(LED_PIN, HIGH);
    Serial.println("pressed");
  } else {
    digitalWrite(LED_PIN, LOW);
  }
  delay(50);  // crude debounce
}
```

## Why the logic is inverted

`INPUT_PULLUP` enables a ~30 kΩ resistor from the pin to +5V. With the button open:

- Pin is pulled up to 5V through 30 kΩ → `digitalRead()` returns **HIGH**.

With the button closed (pin shorted to GND):

- 5V drives current through the 30 kΩ to ground; the pin sits at ~0V → `digitalRead()` returns **LOW**.

So `LOW = pressed`. This is the second most common bug in the Lesson 2 button lab (after forgetting `INPUT_PULLUP` entirely):

```cpp
// Wrong — LED comes on when *not* pressed
if (digitalRead(BUTTON_PIN) == HIGH) {
  digitalWrite(LED_PIN, HIGH);
}
```

## Debouncing

Mechanical buttons "bounce" — closing once produces multiple HIGH-LOW transitions over a few milliseconds. The `delay(50)` in the example above is the curriculum-level debounce. A tighter pattern using edge detection:

```cpp
int lastReading = HIGH;

void loop() {
  int reading = digitalRead(BUTTON_PIN);
  if (lastReading == HIGH && reading == LOW) {
    // Just-pressed edge
    Serial.println("pressed");
    delay(50);  // settle
  }
  lastReading = reading;
}
```

## When to use external pull-up instead of INPUT_PULLUP

- Wire length > ~30 cm from the button to the pin — the internal 30 kΩ is too weak to keep noise out. Use external 10 kΩ.
- Pin is being shared with something that needs the line at a specific voltage when "open" — explicit external resistor is more predictable.
- For SCALE Lab 2 labs, `INPUT_PULLUP` is the curriculum's recommended path.

See also: [Pushbutton Switch](Pushbutton-Switch), [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors), [pinMode Setup](pinMode-Setup), [Digital vs Analog](Digital-vs-Analog), [Source — Curriculum Plan](Source-Curriculum-Plan).
