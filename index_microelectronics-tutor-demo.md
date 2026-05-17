---
type: index
up: "[[Home_microelectronics-tutor-demo]]"
---

# Index — microelectronics-tutor-demo

Catalog of all wiki pages, organized by category. This wiki is the course knowledge base behind a conference demo of the wiki-llm pattern applied to undergraduate microelectronics education — see `docs/demo/PLAN.md` in the main repo.

## Overview

- [Home](Home_microelectronics-tutor-demo) — Project summary and navigation
- [SCHEMA](SCHEMA_microelectronics-tutor-demo) — Wiki conventions
- [Log](log_microelectronics-tutor-demo) — Chronological record of wiki updates

## Sources (curriculum PDFs)

- [Source — Curriculum Plan](Source-Curriculum-Plan) — SCALE 2026 rev a; lesson outlines, KSAs, troubleshooting Q&A
- [Source — Arduino Lab Student Form](Source-Arduino-Lab-Student) — Student-facing lab activity form
- [Source — Instructor Lab Form](Source-Instructor-Lab-Form) — Instructor-side form with SCALE competency mapping + grading rubric
- [Source — Elegoo Kit Inventory](Source-Elegoo-Kit-Inventory) — Full 34-item ELEGOO Super Starter Kit parts list

## Components Cluster — [Components Cluster](Components-Cluster)

The physical parts students wire on the breadboard.

- [Arduino Uno Board](Arduino-Uno-Board) — ATmega328P microcontroller board, pinout, PWM pins
- [Breadboard Wiring](Breadboard-Wiring) — solderless breadboard layout, power rails, common mistakes
- [LED Basics](LED-Basics) — single-color LED, polarity, forward voltage, why a resistor
- [RGB LED](RGB-LED) — 4-leg additive color mixing, PWM channels, the demo Scenario 2 component
- [Current Limiting Resistor](Current-Limiting-Resistor) — Ohm's law sizing, 220 Ω canonical value
- [Pushbutton Switch](Pushbutton-Switch) — momentary tactile button, INPUT_PULLUP wiring
- [Active Buzzer](Active-Buzzer) — built-in oscillator, on/off only
- [Passive Buzzer](Passive-Buzzer) — externally driven, tone() function, plays melodies
- [Servo Motor](Servo-Motor) — SG90, pulse-width position control, Servo library
- [Photoresistor](Photoresistor) — LDR, voltage divider, analogRead

## Concepts Cluster — [Concepts Cluster](Concepts-Cluster)

The electrical and circuit ideas underneath the parts.

- [Digital vs Analog](Digital-vs-Analog) — HIGH/LOW vs continuous, Arduino interpretation
- [Pulse-Width Modulation](Pulse-Width-Modulation) — duty cycle, the six PWM pins on the Uno
- [Common Anode vs Common Cathode](Common-Anode-vs-Common-Cathode) — RGB LED polarity, inverted logic
- [Forward Voltage](Forward-Voltage) — color-dependent V_f, the diagnostic-question concept
- [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors) — why bare inputs read junk
- [pinMode Setup](pinMode-Setup) — declaring direction; missing-pinMode bug

## Code Patterns Cluster — [Code Patterns Cluster](Code-Patterns-Cluster)

Arduino sketch idioms.

- [Arduino Sketch Structure](Arduino-Sketch-Structure) — `setup()` and `loop()` skeleton
- [Blink Pattern](Blink-Pattern) — Lesson 1 starter sketch
- [analogWrite for PWM](analogWrite-for-PWM) — 0–255 duty values, PWM-only pins
- [digitalRead with Pullup](digitalRead-with-Pullup) — button reading without external pull-up
- [Serial Monitor Debugging](Serial-Monitor-Debugging) — `Serial.print` as first debug tool
