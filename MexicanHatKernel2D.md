[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### MexicanHatKernel2D

#### Description

Convolves the input with a difference of two Gaussian interaction
kernels along two dimensions. The element can be used in particular to
implement an interaction pattern of local excitation and surround
inhibition (”mexican hat”).

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaExcY, sigmaExcX` - width parameters of the excitatory kernel
    component along the vertical and horizontal axes

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInhY, sigmaInhX` - width parameters of the inhibitory kernel
    component along the vertical and horizontal axes

-   `amplitudeInh` - amplitude of the inhibitory kernel component (the
    inhibitory component is subtracted from the excitatory one, so a
    positive value of `amplitudeInh` corresponds to actual inhibition)

-   `circularY, circularX` - flags indicating whether the convolution is
    performed in a circular fashion along each dimension; default value
    is true

-   `normalized` - flag indicating whether each kernel component is
    normalized before scaling it with the amplitude; default value is
    true

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Components

-   `output` - result of the input’s convolution with the interaction
    kernel

-   `kernelExcX` - horizontal excitatory component of the interaction
    kernel (scaled with excitatory amplitude)

-   `kernelExcY` - vertical excitatory component of the interaction
    kernel (not scaled)

-   `kernelInhX` - horizontal inhibitory component of the interaction
    kernel (scaled with inhibitory amplitude)

-   `kernelInhY` - vertical inhibitory component of the interaction
    kernel (not scaled)

#### Inputs

The `MexicanHatKernel2D` must have exactly one input whose size matches
the element’s `size` parameter.
