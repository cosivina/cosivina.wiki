[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### MobileRobotArena

#### Description

Provides a simulation of a mobile robot moving in an arena. Inputs to
the element control the movement of the robot. The robot can detect
targets in the arena with an array of directed sensors. The element
provides as components the robot’s position (a two-element vector), its
orientation, the raw values of the sensor array, and these values
projected onto the orientation space (with a Gaussian profile of fixed
width scaled with the sensor output for each sensor). Number and
direction of sensors can be adjusted by manually changing the parameter
`sensorAngles` (requires initalization).

#### Parameters

-   `arenaSize` - size of simulated rectangular arena (a two-element
    vector)

-   `robotSize` - diameter of the simulated cylindrical robot

-   `targetSize` - diameter of the simulated sensor targets

-   `robotPoseInit` - initial pose of the robot (three-element vector
    specifying position and orientation)

-   `sensorAngles` - angular positions of the sensors on the cylindrical
    robot; this parameter also determines the number of simulated
    sensors

-   `sigmaSensor` - measure for the sensors’ opening angle

-   `sensorOutputSize` - size of the component `sensorOutput` (see
    below)

-   `sigmaOutput` - width parameter of the Gaussian that each sensor
    contributes to the component `sensorOutput`

-   `forwardSpeed` - forward speed of the robot, or scaling factor of
    the forward speed if the element receives two inputs

-   `sensorNoiseLevel` - level of random noise added to the sensor
    responses

-   `sensorOutputZeroPosition` - position of the robot’s forward
    direction when angular space is mapped to vector `sensorOutput`

#### Components

-   `robotPosition` - the current position of the robot (as two-element
    vector)

-   `robotPhi` - the current orientation of the robot

-   `rawSensorValues` - vector of sensor responses, with one entry for
    each sensor

-   `sensorOutput` - vector that can be used to feed the sensor
    responses as input into a field; the vector samples angular space;
    for each sensor, a Gaussian profile of fixed width `sigmaOutput` is
    created centered on the angular position of the sensor; this
    Gaussian profile is scaled with response of the sensor

#### Inputs

The element can receive either one or two inputs: The first one is the
rate of change of the robot’s heading direction; the optional second one
is a forward speed. If the second input is provided, it is scaled with
the parameter `forwardSpeed`, otherwise `forwardSpeed` is taken directly
as the robot’s speed.
