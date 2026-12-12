# Block Diagram

I designed the master board, operator interface and local supply. The four ports along the lower edge connect to separate controllers. Lines show functional connections. Each ribbon has its own connector.

~~~mermaid
flowchart TB
    P["DC input / F1 / LM7805"] --> M["Owen Callaway - PIC18F57Q43"]
    B["Up / Down / Select / Back"] --> M
    M --> L["20 x 4 LCD"]
    M --> D["4 status LEDs"]
    M --> A["Motor - Mimi Nadutey"]
    M <--> R["LiDAR - Landon Kuhman"]
    C["Cliff - Jaedyn Harris"] --> M
    M --> S["Spray - Tan Thanh Huynh"]
~~~

[Editable diagram in this page's Markdown](https://github.com/turtleoc/ocallawa_RAS304_F26/blob/main/docs/01-Block-Diagram/Block-Diagram.md)

## How each part helps

These are the [team's design goals](https://ras4-f26-2028-team-1.github.io/RAS304-F26-team1.github.io/product-requirements/).

Part | Purpose | Goal
---|---|---
Power supply | Provides 5 V to the board. Its power use affects battery life. | Four hours of use (PR-2)
Controller | Checks whether the other boards are ready. | Safe startup (PR-13)
Buttons | Let the operator choose a pattern and request a start. | Operator control (PR-13)
LCD | Shows the pattern and sensor warnings. | Clear status and errors (PR-14, PR-15)
LEDs | Let me check the indicators during setup. | Visible status (PR-15)
Motor board | Moves the robot along the pattern. | Marks within 3 cm of the plan (PR-1)
LiDAR | Reports obstacles ahead. | Stop at least 30 cm away (PR-9)
Cliff sensor | Detects an edge in the floor. | Stop before a drop over 5 cm (PR-10)
Spray board | Starts and stops marking the floor. | Stop spraying within 0.5 seconds (PR-12)
Ribbon cables | Let us replace one board at a time. | Easy repairs (PR-17)
