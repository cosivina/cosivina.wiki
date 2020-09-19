[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### Convolution

#### Description

Performs a convolution between two one- or two-dimensional inputs.
Either input can be flipped horizontally and vertically (i.e. rotated by
180 degree) to effectively perform a correlation.

#### Parameters

-   `size` - size of the result of the convolution operation

-   `flipInputs` - integer value coding which of the inputs should be
    flipped; in the constructor, two separate boolean arguments are
    required to indicate separately whether the first and/or the second
    input should be flipped before the convolution

-   `shape` - shape of the convolution, as in the Matlab function
    `conv2`; can be ’full’, ’same’, or ’valid’

#### Components

-   `output` - the result of the convolution

#### Inputs

The `Convolution` element takes exactly two inputs, and the size of the
matrix resulting from the convolution between them must match the `size`
parameter of the element.
