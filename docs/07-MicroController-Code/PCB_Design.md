# Microcontroller Code

[Download the MPLAB X project](RAS304_PCB.zip){ .md-button }

## Menu operation

Use Up and Down to highlight an entry. Select opens the pattern list, print screen or status screen. Back clears the print request. The status screen lets the operator test each LED and then all four at once.

## Team code

The ZIP contains the menu and LED test. The [team appendix](https://ras4-f26-2028-team-1.github.io/RAS304-F26-team1.github.io/appendix/) includes the later sensor and motor code.

The robot needs a print request and a clear path before it can drive. If the master goes one second without a LiDAR update, it treats the connection as lost.

[View the PIC pin list](../02-Component-Selection/Component-Selection.md)

![Populated master board](PCB_IRL.png)
