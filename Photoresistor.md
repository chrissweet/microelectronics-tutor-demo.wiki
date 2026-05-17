---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Digital-vs-Analog]]"
tags: [sensor, analog, ldr, light]
---

# Photoresistor

Also called an LDR (light-dependent resistor) or photocell. Its resistance falls as ambient light increases — dark might be ~1 MΩ, full sun ~1 kΩ. The kit ships two. Lesson 3 uses it as the first analog sensor input.

## Reading a varying resistance

A photoresistor by itself isn't readable — the Arduino's analog input pins read voltage, not resistance. The standard trick is a **voltage divider**: the photoresistor in series with a fixed resistor, with the midpoint tapped into an analog pin.

```
+5V ── photoresistor ──┬── A0
                       │
                       └── 10 kΩ ── GND
```

- **Bright light:** photoresistor's resistance is low, so most of the 5V drops across the 10 kΩ → A0 reads near 5V → `analogRead()` returns near 1023.
- **Dark:** photoresistor's resistance is high, so most of the 5V drops across it → A0 reads near 0V → `analogRead()` returns near 0.

(Swap photoresistor and 10 kΩ to invert the polarity if you want bright = low value.)

## Code

```cpp
const int LDR_PIN = A0;

void setup() {
  Serial.begin(9600);
}

void loop() {
  int reading = analogRead(LDR_PIN);   // 0–1023
  Serial.println(reading);
  delay(200);
}
```

`analogRead()` returns a 10-bit integer (0–1023) representing the voltage 0–5V. Print to [Serial Monitor Debugging](Serial-Monitor-Debugging) and watch the value change as you cover the sensor with a hand.

## Calibrating

Raw readings vary by ambient brightness, the specific photoresistor, and the divider resistor. Don't hardcode a threshold — measure your room's range first:

```cpp
const int DARK = 200;    // measured by covering the LDR
const int BRIGHT = 800;  // measured under a desk lamp

if (reading < DARK + (BRIGHT - DARK) / 2) {
  // it's "dark" — turn on the LED
}
```

## A real Lesson 3 use

The classic photoresistor lab is **a light-following or light-avoiding behavior**: read the LDR, branch on the value, drive an LED or servo. It exercises analog input, conditional logic, and PWM output in one circuit.

See also: [Digital vs Analog](Digital-vs-Analog), [Arduino Uno Board](Arduino-Uno-Board), [Serial Monitor Debugging](Serial-Monitor-Debugging), [Source — Curriculum Plan](Source-Curriculum-Plan).
