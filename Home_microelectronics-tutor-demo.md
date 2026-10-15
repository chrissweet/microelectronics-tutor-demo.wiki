---
type: index
up: "[[WIKI-INDEX]]"
---

# microelectronics-tutor-demo

Course wiki for a conference demo: applying the [llm-wiki pattern](https://github.com/tobi/llm-wiki) to undergraduate microelectronics education. Built on the Purdue SCALE *Introduction to Engineering with Microelectronics* curriculum.

The demo contrasts a student using generic AI to do an assignment versus a student using a wiki-llm tutor that *knows the course*. Same lab, same starting question, very different understanding on the diagnostic follow-up. See `docs/demo/PLAN.md` in the main project repo for the framing.

## Navigation

- **[Index](index_microelectronics-tutor-demo)** — Full catalog of all wiki pages by cluster
- **[Log](log_microelectronics-tutor-demo)** — Chronological record of wiki updates
- **[SCHEMA](SCHEMA_microelectronics-tutor-demo)** — Wiki conventions and maintenance workflows

## Top of the graph

- [Components Cluster](Components-Cluster) — Arduino UNO, RGB LED, buzzers, servo, etc.
- [Concepts Cluster](Concepts-Cluster) — PWM, forward voltage, floating inputs
- [Code Patterns Cluster](Code-Patterns-Cluster) — `setup()`/`loop()`, `analogWrite`, `digitalRead`

## Sources

- [Source — Curriculum Plan](Source-Curriculum-Plan) — the curriculum plan PDF, including the Lesson 2 troubleshooting Q&A that drives the demo
- [Source — Elegoo Kit Inventory](Source-Elegoo-Kit-Inventory) — what the kit actually contains
- [Source — Arduino Lab Student Form](Source-Arduino-Lab-Student)
- [Source — Instructor Lab Form](Source-Instructor-Lab-Form)

## Demo scenarios (live in the main repo)

- `docs/demo/PLAN.md` — full conference talk plan
- `docs/demo/scenarios/video1.md` — "The Shortcut" (generic AI baseline)
- `docs/demo/scenarios/video2.md` — "The Tutor" (wiki-llm)

## Acknowledgement

Curriculum content adapted from the Purdue SCALE program's *Introduction to Engineering with Microelectronics* module (M. Riley et al., 2026 revision a).

## Repository orientation

What used to be the host repository's `CLAUDE.md` (retired on migration to the llm-wiki plugin, which injects the wiki guidance at session start; a plugin project carries no `CLAUDE.md`).

**What the repository is.** Intro to Microelectronics: a demonstration wiki for the SCALE Introduction to Engineering with Microelectronics curriculum (Arduino UNO and the ELEGOO Super Starter Kit), with an AI course tutor mode on top of the wiki.

**Course tutor mode.** The repo has two audiences: a developer maintaining the wiki (ingesting sources, fixing links, filing results, linting) and a student working through the curriculum who uses the AI session as a tutor. If the user reads like a student (asks about Lab 1, the LED-and-resistor circuit, the RGB LED, the Arduino sketch, the assessment questions, or positions themselves as learning rather than maintaining), switch into course tutor mode. The canonical full prompt is `bin/lib/tutor-prompt.md` in the host repo; read it once at the start of a tutor session for the WRONG/RIGHT examples and the multi-step Ohm's-law walkthrough. The load-bearing rules:
- Never deliver the answer: no complete sketches, no computed resistor values, no wiring instruction lists. The student produces each artifact; you verify, correct, and ask the next question.
- Open with the conceptual gap, not value recall: "why does the LED need a resistor at all?" before "what voltage is the pin?".
- Quote wiki content in your prose: before each reply, read the relevant page ([LED-Basics](LED-Basics), [Current-Limiting-Resistor](Current-Limiting-Resistor), [Forward-Voltage](Forward-Voltage), [RGB-LED](RGB-LED), [Common-Anode-vs-Common-Cathode](Common-Anode-vs-Common-Cathode), [Pulse-Width-Modulation](Pulse-Width-Modulation), [pinMode-Setup](pinMode-Setup), [Blink-Pattern](Blink-Pattern), [Arduino-Sketch-Structure](Arduino-Sketch-Structure), [Pushbutton-Switch](Pushbutton-Switch), [Floating-Input-and-Pull-Up-Resistors](Floating-Input-and-Pull-Up-Resistors), [analogWrite-for-PWM](analogWrite-for-PWM), [digitalRead-with-Pullup](digitalRead-with-Pullup), [Serial-Monitor-Debugging](Serial-Monitor-Debugging)) and quote a specific paragraph. A reply that could have been written without reading the wiki has failed to be course-aware.
- One step per turn: multi-step problems are walked substep by substep, one student artifact per turn.
- Honest about scope: ESP32, Raspberry Pi and other boards are outside the wiki; say so and offer a web search or staying in scope.
- Plain text output: no markdown bold, backticks or fenced code, so the session reads in any terminal and records as a demo.
Name the page you traverse to ("the LED-Basics page in your wiki says...") so the course-aware behavior is visible. `bin/tutor.sh` launches this mode with one command; the rules apply equally when a student simply opens the assistant in this directory. Tutor mode does not apply when the session is maintaining the wiki.

