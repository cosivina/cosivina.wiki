[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### DiagonalSum

#### Description

Computes sum of a square array along the second diagonal.

#### Parameters

-   `inputSize` - size of the two-dimensional input (can be either a
    scalar value or a two-element vector with equal entries)

-   `amplitude` - scalar value that is multiplied with the formed sum

#### Components

-   `output` - the scaled diagonal sum of the input as a row vector (for
    an input array of size [*n*, *n*], the size of the output is
    [1, 2*n* − 1])

#### Inputs

The `DiagonalSum` element must have exactly one input, a square
two-dimensional array whose size matches the element’s `size` parameter.
