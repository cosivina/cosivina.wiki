[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### History

#### Description

Element that stores its input at specified times. A vector of simulation
times `[t_1, ..., t_K]` must be specified.
The input to the element at those times is then stored in a *K*x*N*
matrix if the input is a vector of size *N*, or in a *N*x*M*x*K*
matrix if the input is a matrix of size *N*x*M*. (Note: No input is
stored if no Euler step occurs exactly at a specified time
`t_i`, e.g. if `t_i = 31.5` and the step size
of the simulation is 1, with steps occurring at `t = 31` and `t = 32`.)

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
