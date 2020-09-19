[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### GaussKernel2D

#### Description

Convolves a two-dimensional input with a two-dimensional Gaussian
interaction kernel. The convolution is internally performed separately
along the two dimensions for computational efficiency.

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaY` - width parameter of the Gaussian kernel for the vertical
    axis

-   `sigmaX` - width parameter of the Gaussian kernel for the horizontal
    axis

-   `amplitude` - amplitude of the Gaussian kernel

-   `circularY` - flag indicating whether the vertical convolution is
    performed in a circular fashion (i.e., values at the left end of the
    input can affect the output at the right end and vice versa);
    default value is true

-   `circularX` - flag indicating whether the horizontal convolution is
    performed in a circular fashion; default value is true

-   `normalized` - flag indicating whether the Gaussian kernel is
    normalized before scaling it with the amplitude; default value is
    true

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Components

-   `output` - the result of the input’s convolution with the
    interaction kernel

-   `kernelX` - the horizontal component of the interaction kernel
    (incorporating the `amplitude` parameter)

-   `kernelY` - the vertical component of the interaction kernel

#### Inputs

The `GaussKernel2D` element must have exactly one input whose size
matches the element’s `size` parameter.
