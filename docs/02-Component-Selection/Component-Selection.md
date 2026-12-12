# Component Selection

## Major components

Part | Why I chose it
---|---
PIC18F57Q43 Curiosity Nano | It has enough pins for the controls and matches the other team boards.
DFRobot DFR0154 LCD | Four rows give me room to show the pattern and robot status together.
LM7805 regulator | It supplies 5 V and came with our kit.

## PIC pin assignments

Connection | PIC pin
---|---
Up | RA0
Down | RA1
Select | RB2
Back | RF6
LED 1 | RA4
LED 2 | RD0
LED 3 | RC7
LED 4 | RE2
LCD clock (SCL) | RC2
LCD data (SDA) | RC3
Pull-up power | RF5
LiDAR | RD1 and RD2
Motor signal | RD3

**LCD address** is `0x20`. The LiDAR and motor pins follow the [team code](https://ras4-f26-2028-team-1.github.io/RAS304-F26-team1.github.io/appendix/). The [schematic](../04-Schematic/schematic.md) shows an earlier layout.

## MCC and project settings

Setting | Value
---|---
Clock | 64 MHz
Buttons | Inputs with pull-ups
LEDs | Outputs
LCD | Software I2C
LiDAR | UART2, 9600 baud, 8N1
Timer0 | 1 ms
Interrupts | Timer0 and UART2 receive
PWM1 | 16-bit

## Display options

I chose the $14 DFR0154 because it was easy to connect. The cheaper display was harder to mount, and the OLED offered more detail than the menu needed.

![DFR0154 display](LCD_1.webp){ width="310" }

![ERM2004DNS-1 alternative](LCD_2.webp){ width="220" }
![Hosyond OLED alternative](Hoysond.jpg){ width="220" }

## From dial to buttons

I considered two dials and a rotary encoder. With only a few menu options, four buttons made it easy to scroll, select a pattern and go back.

![WH148 potentiometer](Pot_1.jpg){ width="155" }
![PEC11 encoder](Rotary%201.jpg){ width="155" }
![PTV09A potentiometer](Pot_Small.jpg){ width="155" }
