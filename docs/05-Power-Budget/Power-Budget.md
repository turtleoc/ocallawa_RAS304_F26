# Power Budget

[Original budget and BOM](RAS304.xlsx) - [Course template](PowerBudgetExample.xlsx){ .md-button }

The original worksheet reflects the earlier encoder design. The revised estimate below uses the template margin.

## Estimated power use

I added up the current each part uses with the screen on and all four LEDs lit. The controller current is an estimate.

Load | Quantity | Current each | Total
---|---:|---:|---:
LCD with backlight | 1 | 30 mA | 30 mA
Indicators | 4 | 10 mA | 40 mA
PIC board | 1 | 50 mA | 50 mA
Buttons | 4 | 0.5 mA | 2 mA
R0, if installed | 1 | 5 mA | 5 mA
**Estimated subtotal** | | | **127 mA**

## What I learned

The board needs about **127 mA at 5 V** under these assumptions. Adding the template's 25% margin gives a target of **159 mA**, or about **0.8 W**.

The display and LEDs account for 70 mA, more than half the estimate. Dimming them when the robot is idle could save power. To check the four-hour battery goal, I would measure the whole robot with the motors and sprayer running.
