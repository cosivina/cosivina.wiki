[Home](Home)  
[Class Reference](classReference)  
[Controls](controls)  

RobotArenaControlPanel
----------------------

Control element specifically designed to control and visualize a
`MobileRobotArena` element. The panel opens in separate window, showing
a top-down view of a robot arena with a mobile robot and sensor targets.
Targets can be added or removed using the provided buttons.

The control handle is obtained via the constructor call

    RobotArenaControlPanel(elementLabel, figurePosition, figureTitle)

with the following arguments:

-   `elementLabel` - label of a `MobileRobotArena` element

-   `figurePosition` - position of the figure window on the screen

-   `figureTitle` (optional) - title displayed on the figure window

#### Example

```matlab
h = RobotArenaControlPanel('arena', [500, 50, 600, 720]);
```
