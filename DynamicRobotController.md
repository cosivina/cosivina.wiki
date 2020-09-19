[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### DynamicRobotController

#### Description

Connects the DNF architecture to an E-Puck robot (requires additional
files for the interface) and allows dynamic control of the robot
orientation by specifying its rate of change.

#### Parameters

-   `minWheelVelocity` - minimal velocity for both wheels (velocity is
    set to zero if absolute value of derived from the orientation
    dynamics is lower than this value); avoids poor odometry due to
    erratic robot movements

-   `maxWheelVelocity` - maximum velocity for both wheels

#### Components

-   `position` - robot position relative to its starting position
    (determined from odometry)

-   `orientation` - robot orientation, given in the range [ − *π*, *π*)

#### Inputs

The `DynamicRobotController` takes exactly one input that defines the
rate of change for the robot orientation (in rad per second).
