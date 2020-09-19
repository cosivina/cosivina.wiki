[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### RunningHistory

#### Description

A continuously updated history of the input to this element over the
recent time steps. At specified intervals, the input to this element is
stored into a matrix (same format as in `History`) as first row/layer,
while the content of all other rows/layers get pushed back. The oldest
stored inputs are lost once the history matrix is full.

#### Parameters

-   `size` - size of input (at one time step)

-   `timeSlots` - number of time steps that are stored

-   `interval` - interval between storing times (in simulation time; a
    new input is stored if simulation time modulo interval is zero)

#### Components

-   `output` - matrix of stored inputs (filled with NaN before inputs
    are stored)

#### Inputs

The `RunningHistory` element must have exactly one input whose size
matches the element’s `size` parameter.
