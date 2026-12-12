---
glightbox: false
---

# Hardware V2.0

For a second version, I would keep the same PIC and display. My main changes would make the board easier to connect, test and repair.

![Master board schematic](04-Schematic/finalized_schematic.png)

[View the full schematic](04-Schematic/finalized_schematic.pdf)

## Match the controls to the menu

The revised schematic shows four buttons on the right. I would label them Up, Down, Select and Back on the board so I could connect the panel without looking up each pin.

## Make testing easier

I would add places to check the voltage near the regulator and the screen. If the screen flickered, I could check both spots to see whether the problem started at the power supply or closer to the display.

I would also give each LED a clear label. If the screen stopped working, the lights could still tell me whether the board had power or had lost contact with a sensor.

## Check battery use

The screen and LEDs account for more than half of my [estimated power use](05-Power-Budget/Power-Budget.md). I would try dimming the display while the robot is idle and measure how much power that saves. I would also measure the full board with all four LEDs on so I could compare the result with my estimate.
