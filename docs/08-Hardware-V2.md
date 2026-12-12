# Hardware V2.0

For a second version, I would keep the same PIC and display. My main changes would make the board easier to connect, test and repair.

![Master board schematic](04-Schematic/OpenField.png)

[View the full schematic](04-Schematic/OpenField.pdf)

## Match the controls to the menu

The right side of the schematic still shows the dial I originally planned to use. The final menu uses Up, Down, Select and Back. I would change the drawing and label all four buttons on the board. That would make it easier to connect the panel without having to look up each pin.

## Label the connections

Some connections changed when we put the robot together. For example, the drawing shows Landon's board on RC4 and RC5, but the team code uses RD1 and RD2. I would update the drawing and label each connector by its job. That way, someone replacing the LiDAR board could find the right port without knowing who built it.

## Make testing easier

I would add places to check the voltage near the regulator and the screen. If the screen flickered, I could check both spots to see whether the problem started at the power supply or closer to the display.

I would also give each LED a clear label. If the screen stopped working, the lights could still tell me whether the board had power or had lost contact with a sensor.

## Check battery use

The screen and LEDs account for more than half of my [estimated power use](05-Power-Budget/Power-Budget.md). I would try dimming the display while the robot is idle and measure how much power that saves. I would also measure the full board with all four LEDs on so I could compare the result with my estimate.
