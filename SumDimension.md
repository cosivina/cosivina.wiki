[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### SumDimension

#### Description

Element that computes the sum over one or more dimensions of its input.
Optionally, the result can be scaled with a fixed amplitude, and the
order of dimensions in the formed sum can be changed.

#### Parameters

-   `sumDimensions` - dimension(s) of the input over which the sum is
    computed (either a single integer value or a vector of integers)

-   `size` - size of the element’s output

-   `amplitude` (optional) - scalar value that is multiplied with the
    formed sum (default value is 1)

-   `dimensionOrder` (optional) - order in which the non-singleton
    dimensions of the formed sum should appear in the output; must be a
    vector containing the integers `[1, ..., nDim]` exactly once, where
    `nDim` is the number of dimensions specified in `outputSize`; this
    argument has no effect if the output is a vector (the argument
    `outputSize` can then be used to determine whether the output is a
    row or column vector); default is `[1, ..., nDim]`

#### Components

-   `output` - result of the summation and scaling; if the result of the
    summing operation is a one-dimensional vector, its shape (row or
    column vector) is controlled by the parameter `size`.

#### Inputs

The `SumDimension` element must have exactly one input. After summing
along the specified dimensions, its size must match the element’s `size`
parameter.
