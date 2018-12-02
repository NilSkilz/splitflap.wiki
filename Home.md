# Splitflap Wiki



# Splitflap Kit v0.5/v1.0 Instructions #

1. Print the parts
2. Print the letter flaps
3. Cutting the flaps
4. Enclosure Assembly
5. Sensor Assembly
6. PCB Assembly


In the box:

- 1 Electronics bag
  - 1 Controller PCB
  - 4 Sensor PCBs
  - 4 Magnets
  - components for controller and sensor boards
- 4 laser-cut panels
- 2 letter sticker packs
- 4 motors
- 4 sensor cables
- ~165 flaps (160 are necessary)
- ~46 M4 bolts (44 are necessary)
- ~46 M4 nuts (44 are necessary)

Not in the box:

- Arduino Uno
- 12V 2A Power Supply
- Tools:
  - Metric hex key
  - Soldering supplies
  - Calipers or metric ruler
  - Hobby knife
  - Plastic wrap and glass storage container (For applying letter stickers)
  - [if hand-cutting flaps] Badge slot punch


2. Sensor PCB Assembly
https://www.youtube.com/watch?v=vQMnWK6PwJ0&

3. Driver PCB Assembly

[Video coming soon!]

Components with polarity have been labeled with a ⚠️  symbol below - make sure you get the orientation correct!

Recommended assembly order:

- 4 WS2812b RGB LEDs - U5, U6, U7, U8 - center near A B C D labels
  - ⚠️ Make sure to get polarity correct - LED notch aligns with right-angle silkscreen line - top left corner
- Arduino pin headers (BOTTOM SIDE):
  - 2x3 Female header - ISP label on bottom
  - 2 pin straight male header - VIN label on bottom
  - 3 pin straight male header - “Arduino D4 D5 D6” label on bottom
- 470 resistor (Yellow Purple Brown) - R9 (center top side, between the two MIC5842 spots)
- Top left corner:
  -  2 pin straight male header - JP1
  - Yellow LED - D1 (Mot+) - ⚠️ make sure to get polarity correct - match flat side to silkscreen
  - Green LED - D2 (5V)- ⚠️ make sure to get polarity correct - match flat side to silkscreen
  - 2.2k resistor (Red Red Red) - R1
  - 220 resistor (Red Red Brown) - R7
- Capacitors:
  - 100uF electrolytic capacitor - C1 - ⚠️ make sure to get polarity correct
  - 0.1uF capacitor - C2 (to the left of “A” LED)
  - 100uF electrolytic capacitor - C3 - ⚠️ make sure to get polarity correct
- Barrel Jack Connector - top right “5-12V” label
- Sensor connectors (place all of these at once with a sensor cable plugged in across all 3 to ensure proper alignment when soldering)
  - 4 pin straight male header - “GND” label
  - 4 pin straight male header - “5V” label
  - 4 pin straight male header - “A” and “D” labels
- 47k resistors (Yellow Purple Orange) - R3 R4 R5 R6 R10
- Motor connectors - P1 P2 P3 P4 - ⚠️ make sure to get polarity correct (match silkscreen)
- ICs - make absolutely sure to get the polarity correct!!!!
  - MIC5842 - U2 - ⚠️ make sure to get polarity correct (match silkscreen - notch facing left)
  - MIC5842 - U4 - ⚠️ make sure to get polarity correct (match silkscreen - notch facing left)
  - 74HC165 - U3 - ⚠️ make sure to get polarity correct (notch facing bottom - see right-angle silkscreen line near pin 1)

You should have the following parts left over:

- 4x 4mm Neodymium magnets - these will be used in the mechanical assembly below
- Jumper connector - this is an optional component for advanced users - it can be placed on JP1 to power the Arduino from the driver board’s motor power supply (rather than being powered from the computer it’s plugged into via USB).
4. Mechanical Assembly
https://www.youtube.com/watch?v=zHM8W6Rm2i4&

5. Applying Letter Stickers
https://www.youtube.com/watch?v=3lFECISLwyI&

6. Final Assembly and Calibration

[Coming soon!]
