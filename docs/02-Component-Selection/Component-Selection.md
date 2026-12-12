# Component Selection

## Final design

I kept the DFR0154 display and switched from a dial to four buttons. Up, Down, Select and Back cover everything I need for the menu.

Part | Quantity | Why I chose it
---|---:|---
PIC18F57Q43 Curiosity Nano | 1 | Matches the other team boards and has enough pins for the controls.
DFR0154 LCD | 1 | Shows the pattern and status together using two signal wires.
LM7805 | 1 | Provides 5 V and came with the kit.

## MCC configuration

Connection | PIC pins
---|---
Up / Down | RA0 / RA1
Select / Back | RB2 / RF6
LEDs 1 to 4 | RA4, RD0, RC7, RE2
LCD clock / data | RC2 / RC3
Pull-up power | RF5
LiDAR | RD1 / RD2
Motor signal | RD3

The PIC runs at 64 MHz. MCC sets the buttons as inputs with pull-ups, the LEDs as outputs and initializes PWM1. The LCD uses software I2C at address `0x20`.

The [team code](../07-MicroController-Code/PCB_Design.md) adds UART2 at 9600 baud, a 1 ms Timer0 tick and receive and timer interrupts.

## Display Module

1. **DFR0154 Display**

   ![DFR0154_Display](LCD_1.webp){style="width:350px; height:300px;"}
   

   | Pros | Cons |
   | :--: | :--: |
   | Low cost US$14.00 | Bulky |
   | Simple pinout | Low backlight contrast |
   | [Link to product](https://www.digikey.com/en/products/detail/dfrobot/DFR0154/7597130) | |

2. **ERM2004DNS-1 Display**

   ![ERM2004DNS-1 Display](./LCD_2.webp){style="width:350px; height:300px;"}

   | Pros | Cons |
   | :--: | :--: |
   | Low cost US$7.79 | Complex pinout without additional module |
   | High contrast | Difficult mounting |
   | [Link to product](https://www.buydisplay.com/arduino-black-lcd-20x4-i2c-code-character-module-display-high-contrast) | |

3. **Hosyond 2.42 SSD1309 Display**

   ![Hosyond 2.42 SSD1309 Display](./Hoysond.jpg){style="width:350px; height:300px;"}

   | Pros | Cons |
   | :--: | :--: |
   | Low cost US$15.99 | Complex setup |
   | High pixel count | Fragile |
   | Simple pinout | |
   | [Link to product](https://www.amazon.com/Hosyond-inches-Display-SSD1309-Arduino/dp/B0G2RFLG1L/ref=sr_1_6?crid=2HMQACBZAN3Q7&dib=eyJ2IjoiMSJ9.Ow-e3_XoNgJW80RouUdQqt4rlTLRowULCs2eUHuLKh96rkOY7GfjGB9KO0b7LyYqkyDlR1Ymn0NjqUqPQ70i80z5Sw-e0HjGJRmJqaxuNWIXu2UgdwsEo4fIA0577m17iI01nDo7AWc9VjutFklhJ8ao0h4QHvXN__vHZTHHWMenyxvrRRYt3nBW_Jx11xhLwyEYtGaQqTf0qUNSZ8qS3zPj4jELu1l4KGe8Vm8Ufag.oeDuK4QLR1GEmp0xCKYhCaBLAN5Yi-H5MR_y_ucGP58&dib_tag=se&keywords=hoysond+2.4+oled&qid=1792512474&sprefix=hoysond+2.4+ole%2Caps%2C177&sr=8-6) | |

**Choice:**

> **DFR0154 LCD Display:** Its simplistic pinout allows the design to become significantly less complex.

## Original dial options

I originally considered a dial for scrolling through the menu.

1. **WH148 B10K Potentiometer**

   ![WH148 B10K Potentiometer](./Pot_1.jpg){style="width:350px; height:300px;"}

   | Pros | Cons |
   | :--: | :--: |
   | Low cost US$6.99 | Impact sensitive |
   | Simple pinout | Limited rotation |
   | Easy to setup | |
   | [Link to product](https://www.amazon.com/dp/B07WWLC33K?lv=shuf&channelId=500&plpRedirect=mhFallback) | |

2. **PEC11-4215F-S24 Rotary Encoder**

   ![PEC11-4215F-S24 Rotary Encoder](./Rotary%201.jpg){style="width:350px; height:300px;"}

   | Pros | Cons |
   | :--: | :--: |
   | Low cost US$4.50 | Impact sensitive |
   | Unlimited rotation | Complex pinout |
   | Larger physical size | Complex setup |
   | [Link to product](https://www.adafruit.com/product/377) | |

3. **PTV09A-4215F-B103 Potentiometer**

   ![PTV09A-4215F-B103 Potentiometer](./Pot_Small.jpg){style="width:350px; height:300px;"}

   | Pros | Cons |
   | :--: | :--: |
   | Very low cost US$0.89 | Impact sensitive |
   | Simple analog interface | Limited rotation |
   | Easy to connect | Small size (9mm) |
   | [Link to product](https://www.digikey.com/en/products/detail/bourns-inc/PTV09A-4215F-B103/3820584) | |
