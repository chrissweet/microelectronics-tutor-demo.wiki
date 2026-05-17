---
type: source-summary
up: "[[Home_microelectronics-tutor-demo]]"
tags: [curriculum, scale, lesson-plan]
---

# Source — SCALE Curriculum Plan (2026 rev a)

Summary of `docs/curriculum/Scale_Currriculum_Plan_2026_rev_a.pdf`: the Purdue SCALE *Introduction to Engineering with Microelectronics* curriculum plan. This is the seed source for the wiki — the troubleshooting Q&A inside it doubles as pre-written demo dialog for the tutor.

## Course outline

- 5 class sessions, ≈10 hours total.
- Description: "Construct various electronic circuits on a breadboard, controlled by the Arduino UNO microprocessor."
- Required kit: Arduino UNO R3 + ELEGOO Super Starter Kit + Arduino IDE.

## Learning outcomes

- Introductory knowledge of solid-state devices (diodes, LEDs, transistors).
- Introductory knowledge of PWM, sensors, potentiometers, photoresistors.
- Basic understanding of microcontroller programming.

## Three named lessons

### Lesson 1 — Arduino Serial Communication and Basic Circuit Control (2h)

- Setup IDE and Serial Monitor, complete the Blink lab.
- KSAs: wiring/testing a control circuit, diagnostic tools (multimeter, oscilloscope), fault identification, processes and workflows.
- **Assessment questions (verbatim):**
  - What is the first line of code in the Blink program?
  - How is the polarity of an LED marked?
  - How is the value of a resistor displayed?
  - Why is it important to put a resistor in series with an LED?
  - What is the code to change the blink speed of the LED?

### Lesson 2 — Digital Electronics (4h)

- Wire and program RGB LED, pushbutton, active and passive buzzers.
- KSAs: digital I/O, additive color mixing, current limiting, breadboard wiring, pinMode configuration, debugging.
- **Instructor troubleshooting Q&A (the demo's primary content source):**
  - *Why do I need a resistor on the RGB LED?* — Overcurrent protection; different colors have different forward voltages.
  - *Why isn't my RGB LED showing the correct color?* — Incorrect pin order, common anode vs. common cathode, PWM pin usage.
  - *Why does my button input behave inconsistently?* — Floating inputs; need for pull-up or pull-down resistors or `INPUT_PULLUP`.
  - *Why does the active buzzer only turn on/off while the passive buzzer plays tones?* — Internal oscillator vs. externally driven frequency.
  - *Why does my code compile but not behave correctly?* — Logic errors, incorrect pin assignments, missing `pinMode()` statements.

### Lesson 3 — Pulse-Width Modulation (4h)

- Servo motor + relay + sensor + joystick + IR receiver integration.
- KSAs: motion control, power and safety, sensor feedback, human input, remote control.
- Recommended split: 2–3 sub-sessions or clear checkpoints.

## Grading rubric

| Category | Criteria | Points |
| --- | --- | --- |
| Safety & Professional Practice | Follows safety rules, clean station | 10 |
| Procedure Execution | Completes required steps; proper setup | 25 |
| Data Quality | Accurate measurements/logs, units, repeats | 20 |
| Analysis & SCALE Relevance | Explains results, risks, lifecycle | 25 |
| Documentation | Clear submission, evidence attached | 20 |

## Why this source matters for the demo

The Lesson 1 assessment questions are direct demo prompts (Video 1 uses "Why is it important to put a resistor in series with an LED?" verbatim). The Lesson 2 troubleshooting Q&A is essentially a ready-made dialogue: the wiki-llm tutor's responses to "My RGB LED isn't showing the right color" mirror the instructor's expected answer chain — common-anode/cathode, PWM pin usage, `pinMode` — which is exactly the graph traversal the demo wants to show.

See also: [Source — Arduino Lab Student Form](Source-Arduino-Lab-Student), [Source — Instructor Lab Form](Source-Instructor-Lab-Form), [Source — Elegoo Kit Inventory](Source-Elegoo-Kit-Inventory), [LED Basics](LED-Basics), [RGB LED](RGB-LED), [Current Limiting Resistor](Current-Limiting-Resistor), [Common Anode vs Common Cathode](Common-Anode-vs-Common-Cathode), [Pulse-Width Modulation](Pulse-Width-Modulation), [Floating Input and Pull-Up Resistors](Floating-Input-and-Pull-Up-Resistors), [pinMode Setup](pinMode-Setup).
