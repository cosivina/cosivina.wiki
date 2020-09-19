[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### Interpolation1D

#### Description

Computes the output by interpolating from the input at specified
positions, using the Matlab function `interp1`.

#### Parameters

-   `size` - size of the output of the element

-   `interpolationPoints` - vector containing the positions at which the
    input vector should be interpolated

-   `method` - interpolation method (see Matlab documentation on
    `interp1` for further information)

-   `extrapValue` - value with which the input is padded for
    extrapolation (if interpolation points are outside of the range
    [1, *n*], *n* being the length of the input)

#### Components

-   `output` - the result of the interpolation

#### Inputs

The `Interpolation1D` element must have exactly one one-dimensional
input.
