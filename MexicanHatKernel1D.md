[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### MexicanHatKernel1D

#### Description

Convolves the input with a difference of two Gaussian interaction
kernels along one dimension (horizontally). The element can be used in
particular to implement an interaction pattern of local excitation and
surround inhibition (”mexican hat”). Typically this element is used for
one-dimensional inputs, but it may also be used with two-dimensional
inputs if convolution only along the horizontal dimension is desired.

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaExc` - width parameter of the excitatory kernel component

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInh` - width parameter of the inhibitory kernel component

-   `amplitudeInh` - amplitude of the inhibitory kernel component (the
    inhibitory component is subtracted from the excitatory one, so a
    positive value of `amplitudeInh` corresponds to actual inhibition)

-   `circular` - flag indicating whether the convolution is performed in
    a circular fashion; default value is true

-   `normalized` - flag indicating whether each kernel component is
    normalized before scaling it with the amplitude; default value is
    true

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Components

-   `output` - result of the input’s convolution with the interaction
    kernel

-   `kernel` - interaction kernel

#### Inputs

The `MexicanHatKernel1D` must have exactly one input whose size matches
the element’s `size` parameter.
