---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Curriculum-Plan]]"
related: "[[Active-Buzzer]]"
tags: [buzzer, output, audio, tone]
---

# Passive Buzzer

A piezo transducer with **no internal oscillator**. Applied DC produces a brief click as the diaphragm moves once, then silence. To produce a sustained tone you have to *toggle* its pin at the audio frequency you want to hear. This makes it more flexible than the [Active Buzzer](Active-Buzzer) — and a little more code.

## The Lesson 2 distinction

> *Why does the active buzzer only turn on/off while the passive buzzer plays tones?* — Internal oscillator vs. externally driven frequency. *(Curriculum Plan, Lesson 2 troubleshooting.)*

- Active = oscillator inside → pin HIGH = sound at fixed pitch.
- Passive = no oscillator → pin must toggle at audio frequency to produce sound at *that* frequency.

## Wiring

Same as active buzzer — two leads, polarized:

```
Arduino D8 ── (+) buzzer (−) ── GND
```

(A series resistor of ~100 Ω is reasonable for limiting current, especially during continuous tones.)

## Code: the `tone()` function

The Arduino core provides `tone(pin, frequency)` and `noTone(pin)` exactly for this case. `tone()` configures a hardware timer to toggle the pin at the requested frequency without blocking `loop()`.

```cpp
void setup() {
  pinMode(8, OUTPUT);
}

void loop() {
  tone(8, 440);   // A4 — 440 Hz
  delay(500);
  tone(8, 523);   // C5 — 523 Hz
  delay(500);
  noTone(8);
  delay(500);
}
```

Frequency range that works well: roughly 200 Hz – 5 kHz. Outside that range, the piezo is inefficient and quiet.

## Gotchas

- **Only one `tone()` at a time.** The Arduino has one hardware timer dedicated to `tone()`; calling it on a second pin stops the first.
- **`tone()` and PWM conflict.** `tone()` uses Timer2, which also controls PWM on pins D3 and D11. Doing both in the same sketch breaks one of them.
- **Don't use `delay()` if you need the tone to overlap other behavior.** `tone(pin, freq, duration)` is non-blocking — the toggle continues while `loop()` proceeds.

## When to pick which buzzer

- Active → status beep, alarm, anything where pitch doesn't matter.
- Passive → melodies, multi-pitch alerts, frequency-encoded data.

See also: [Active Buzzer](Active-Buzzer), [Pulse-Width Modulation](Pulse-Width-Modulation), [pinMode Setup](pinMode-Setup), [Source — Curriculum Plan](Source-Curriculum-Plan).
