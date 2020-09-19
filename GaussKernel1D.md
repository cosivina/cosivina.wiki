[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### GaussKernel1D

#### Description

Convolves an input with a Gaussian interaction kernel along one
dimension (horizontally). Typically this element is used for
one-dimensional inputs, but it may also be used with two-dimensional
inputs if convolution only along the horizontal dimension is desired
(otherwise use GaussKernel2D).

#### Parameters

-   `size` - size of the input and output of the element

-   `sigma` - width parameter of the Gaussian kernel

-   `amplitude` - amplitude of the Gaussian kernel

-   `circular` - flag indicating whether the convolution is performed in
    a circular fashion (i.e., values at the left end of the input can
    affect the output at the right end and vice versa); default value is
    true

-   `normalized` - flag indicating whether the Gaussian kernel is
    normalized before scaling it with the amplitude (for a normalized
    kernel, the amplitude equals the integral over the kernel; without
    normalization, the amplitude equals the value of the kernel at the
    center); default value is true

-   `cutoffFactor` - sets the cutoff factor for the kernel (to make
    computation faster, the kernel function is cut off at a certain
    multiple of sigma, ignoring those parts of the kernel where
    interactions strengths are very small); advised range is 3 to 5 (5
    being the default); set to `inf` to always use full kernel

#### Components

-   `output` - result of the input’s convolution with the interaction
    kernel

-   `kernel` - interaction kernel (incorporating the `amplitude`
    parameter)

#### Inputs

The `GaussKernel1D` element must have exactly one input whose size
matches the element’s `size` parameter.
