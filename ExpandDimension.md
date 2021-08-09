[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ExpandDimension

#### Description

Expands a lower-dimensional input into a higher-dimensional matrix.
Corresponding dimensions in input and output can be specified freely.

Note: In more recent versions of Matlab, it is no longer necessary for
matrices to have the same size in order to be added; they only need to have
compatible sizes and are automatically expanded as necessary. As a
consequence of this, `ExpandDimension` elements can often be omitted or
replaced with a faster `Transpose` element.

#### Parameters

-   `inputSize` - size of the input matrix

-   `outputSize` - size of the output matrix

-   `dimensionMapping` - vector of integers specifying which dimension
    in the input matrix should be mapped to which dimension in the
    output matrix; the size of this vector must match the number of
    dimensions in the input matrix; The i-th entry determines to which
    dimension in the output the i-th dimension of the input is mapped;
    if the input is a vector, this argument may be either a single
    integer, or a two-element vector (since vectors are treated as
    two-dimensional matrcies in Matlab); singleton dimensions in the
    input may be mapped to arbitrary dimensions in the output

#### Components

-   `output` - result of the expansion of the input

#### Inputs

The `ExpandDimension` element must have exactly one input whose size
matches the parameter `inputSize`.
