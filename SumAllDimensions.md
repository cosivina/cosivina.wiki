[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### SumAllDimensions

#### Description

Computes separate sums for the horizontal and vertical dimension as well
as the full sum (over both dimensions) for a two-dimensional input.

#### Parameters

-   `size` - size of the element’s input (from which the output sizes
    are derived)

#### Components

-   `horizontalSum` - sum of the input over the horizontal (second)
    dimension, transposed to yield a row vector (with size [1, *n*] for
    an input of size [*n*, *m*])

-   `verticalSum` - sum of the input over the vertical (second)
    dimension (with size [1, *m*] for an input of size [*n*, *m*])

-   `fullSum` - sum of the input over both dimensions (yielding a scalar
    value)

#### Inputs

The `SumAllDimensions` element must have exactly one input whose size
matches the element’s `size` parameter.
