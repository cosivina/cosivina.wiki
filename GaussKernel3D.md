[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### GaussKernel3D

#### Description

Connective element that performs a convolution with a Gaussian kernel
over three-dimensional space. The convolution is internally performed
separately along each dimension for computational efficiency.

#### Parameters

-   `size` - size of the input and output of the element (must be a
    three-element vector)

-   `sigmaY`, `sigmaX`, `sigmaZ` - width parameters of the Gaussian
    kernel for each dimension

-   `amplitude` - amplitude of the Gaussian kernel

-   `circularY`, `circularX`, `circularZ` - binary flags indicating
    whether the convolution is performed in a circular fashion along
    each dimension (i.e., values at the left end of the input can affect
    the output at the right end and vice versa); default value is true

-   `normalized` - flag indicating whether the Gaussian kernel is
    normalized before scaling it with the amplitude; default value is
    true

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Components

-   `output` - the result of the input’s convolution with the
    interaction kernel

-   `kernelY`, `kernelX`, `kernelZ` - one-dimensional components of the
    interaction kernel

#### Inputs

The `GaussKernel3D` element must have exactly one input whose size
matches the element’s `size` parameter.
