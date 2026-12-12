# Block Diagram

I designed the master board, operator interface and local supply. The four ports along the lower edge connect to separate controllers. Lines show functional connections.

![OpenField master board block diagram](Draw_io.png)

[Block diagram source and image (ZIP)](Block-Diagram.zip)

## How each part helps

Part | Purpose
---|---
Power supply | Provides 5 V to the board. Its power use affects battery life.
Controller | Checks whether the other boards are ready.
Buttons | Let the operator choose a pattern and request a start.
LCD | Shows the pattern and sensor warnings.
LEDs | Let me check the indicators during setup.
Motor board | Moves the robot along the pattern.
LiDAR | Reports obstacles ahead.
Cliff sensor | Detects an edge in the floor.
Spray board | Starts and stops marking the floor.
