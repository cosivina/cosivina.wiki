[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### TimedSwitch

#### Description

A connective element whose output is either zero or mirrors the input,
with switches between these two states occuring at specified simulation
times.

#### Parameters

-   `size` - size of input and output

-   `onTimes` - Nx2 matrix of the form
    `[tStart1, tEnd1; ...; tStartN, tEndN]`; the stimulus is active at
    simulation time *t* if
    *t**S**t**a**r**t*<sub>*k*</sub> \<  = *t* \<  = *t**E**n**d*<sub>*k*</sub>
    for any *k*

#### Components

-   `output` - either the same as the input, or a matrix of zeros

#### Inputs

The `TimedSwitch` element must have exactly one input whose size matches
the element’s `size` parameter.
