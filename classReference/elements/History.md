### History

#### Description

Element that stores its input at specified times. A vector of simulation
times [*t*<sub>1</sub>, . . . , *t*<sub>*K*</sub>] must be specified.
The input to the element at those times is then stored in a *K* × *N*
matrix if the input is a vector of size *N*, or in a *N* × *M* × *K*
matrix if the input is a matrix of size *N* × *M*. (Note: No input is
stored if no Euler step occurs exactly at a specified time
*t*<sub>*i*</sub>, e.g. if *t*<sub>*i*</sub> = 31. 5 and the step size
of the simulation is 1, with steps occurring at *t* = 31 and *t* = 32.)

#### Parameters

-   `size` - size of input (at one time step)

-   `storingTimes` - vector of simulation times at which the input is
    stored

#### Components

-   `output` - matrix of stored inputs (filled with NaN before inputs
    are stored)

#### Inputs

The `History` element must have exactly one input whose size matches the
element’s `size` parameter.
