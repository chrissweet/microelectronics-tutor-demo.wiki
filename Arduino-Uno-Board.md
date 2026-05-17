---
type: concept
up: "[[Components-Cluster]]"
source: "[[Source-Elegoo-Kit-Inventory]]"
tags: [arduino, microcontroller, hardware]
---

# Arduino Uno Board

The microcontroller board at the center of every lab in this curriculum. Programs you write in the Arduino IDE are compiled and uploaded over USB to the Uno's ATmega328P chip; the chip then drives the components on the breadboard.

## What's on the board

- **ATmega328P** microcontroller, 16 MHz, runs sketches you upload.
- **14 digital I/O pins** (D0–D13). Each can be set to `INPUT`, `OUTPUT`, or `INPUT_PULLUP`.
- **6 of those pins are PWM-capable**: D3, D5, D6, D9, D10, D11 — marked with `~` on the silkscreen. These are the only pins where `analogWrite()` does true PWM. See [Pulse-Width Modulation](Pulse-Width-Modulation).
- **6 analog input pins** (A0–A5), 10-bit ADC (0–1023). Used for [Photoresistor](Photoresistor), potentiometer, sensor reads.
- **USB Type-B** for programming and power from a computer.
- **5V and 3.3V** regulated supply rails, plus GND.

## Wiring rules students forget

- Pin 13 has an onboard LED — useful for [Blink Pattern](Blink-Pattern) without any external wiring.
- D0 and D1 double as Serial RX/TX. Wiring components to them while using [Serial Monitor Debugging](Serial-Monitor-Debugging) causes garbage data.
- Power external loads (servo, DC motor) from the 5V rail — but heavy loads should use a separate supply, not the USB rail, because the Uno's regulator is small.

## Workflow

1. Open Arduino IDE, write a sketch with `setup()` and `loop()` (see [Arduino Sketch Structure](Arduino-Sketch-Structure)).
2. Plug in via USB. Select **Tools → Board → Arduino Uno** and the correct serial port.
3. Click **Upload**. The TX/RX LEDs blink during transfer.
4. Open **Serial Monitor** if your sketch uses `Serial.print()`.

## Common gotchas

- "Port not found" → USB cable is charge-only (no data lines), or the board isn't powered. Try a different cable.
- "avrdude error" → wrong board selected, or another program is holding the serial port open.

See also: [Breadboard Wiring](Breadboard-Wiring), [Arduino Sketch Structure](Arduino-Sketch-Structure), [Serial Monitor Debugging](Serial-Monitor-Debugging), [pinMode Setup](pinMode-Setup), [Source — Elegoo Kit Inventory](Source-Elegoo-Kit-Inventory).
