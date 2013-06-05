### SumDimension

#### Description

Computes the sum over one or two dimensions of the input.

#### Parameters

-   `sumDimensions` - dimensions over which the sum is formed (1 for
    vertical, 2 for horizontal, [1, 2] for both)

-   `size` - size of the element’s output

-   `amplitude` - scalar value that is multiplied with the formed sum

#### Components

-   `output` - result of the summation and scaling; if the result of the
    summing operation is a one-dimensional vector, its shape (row or
    column vector) is controlled by the parameter `size`.

#### Inputs

The `SumDimension` element must have exactly one input. After summing
along the specified dimensions, its size must match the element’s `size`
parameter.
