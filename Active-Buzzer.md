---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Passive-Buzzer]]"
tags: [buzzer, output, audio]
---

# Active Buzzer

A piezo buzzer with a built-in oscillator. Apply DC and it emits a fixed-frequency tone (~2.5 kHz) on its own. Remove DC and it goes silent. From the Arduino's perspective, an active buzzer is **identical to an LED**: drive a digital pin HIGH to make sound, LOW to stop.

## The Lesson 2 distinction

The curriculum's troubleshooting Q&A draws the line directly:

> *Why does the active buzzer only turn on/off while the passive buzzer plays tones?* — Internal oscillator vs. externally driven frequency.

That's the whole concept: the active buzzer **contains its own oscillator** and ignores any frequency you'd try to send it. The passive buzzer has *no* oscillator and emits sound only when you toggle its pin at audio rates — see [Passive Buzzer](Passive-Buzzer).

## Identifying which is which

Both buzzers look like small black cylinders with two pins. Tell them apart:

- **Active buzzer**: usually has a sticker on top covering an opening; often marked with a `+` for the polarized pin. Reads ~16 Ω with a multimeter.
- **Passive buzzer**: no sticker, smaller, often marked similarly. Reads only a few ohms.

If you're unsure, briefly apply 5V via a 1 kΩ current limit:

- Continuous tone → active.
- Click then silence → passive.

## Wiring

```
Arduino D8 ── (+) buzzer (−) ── GND
```

Active buzzers are polarized — the longer leg or the `+` pin goes to the positive side. They draw ~30 mA, within the Arduino's per-pin limit (40 mA absolute max, ~20 mA recommended) but at the edge — a 1 kΩ series resistor is a safe habit when not running them at full volume.

## Code

```cpp
void setup() {
  pinMode(8, OUTPUT);
}

void loop() {
  digitalWrite(8, HIGH);  // beep
  delay(500);
  digitalWrite(8, LOW);   // silence
  delay(500);
}
```

Notice: **no `tone()` function**. `tone()` works only on passive buzzers; calling it on an active buzzer just toggles the pin at the requested rate, which fights the internal oscillator.

See also: [Passive Buzzer](Passive-Buzzer), [Digital vs Analog](Digital-vs-Analog), [pinMode Setup](pinMode-Setup), [Source — Curriculum Plan](Source-Curriculum-Plan).
