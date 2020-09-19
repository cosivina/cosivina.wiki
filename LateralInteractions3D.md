[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LateralInteractions3D

#### Description

Connective element that performs a 3D convolution with a Mexican hat
kernel (difference of two Gaussians) with a global component.

#### Parameters

-   `size` - size of the input and output of the element (must be a
    three-element vector)

-   `sigmaExcY`, `sigmaExcX`, `sigmaExcZ` - width parameters of the
    excitatory kernel component for each dimension

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInhY`, `sigmaInhX`, `sigmaInhZ` - width parameters of the
    inhibitory kernel component for each dimension

-   `amplitudeInh` - amplitude of the inhibitory kernel component

-   `amplitudeGlobal` - amplitude of the global kernel component (a
    negative value must be given to create global inhibition)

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

-   `kernelExcY`, `kernelExcX`, `kernelExcZ` - one-dimensional
    excitatory components of the interaction kernel

-   `kernelInhY`, `kernelInhX`, `kernelInhZ` - one-dimensional
    inhibitory components of the interaction kernel

-   `fullSum` - sum of the input over all three dimensions

#### Inputs

The `LateralInteractions3D` element must have exactly one input whose
size matches the element’s `size` parameter.
