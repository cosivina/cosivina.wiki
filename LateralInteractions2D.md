[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LateralInteractions2D

#### Description

Connective element that performs a 2D convolution with a Mexican hat
kernel (difference of two Gaussians) with a global component. The
element also provides the sum of the element’s input (typically the
output of a neural field) along the horizontal, vertical, and both
dimensions, to be used for projections onto lower-dimensional
structures. If no global interactions are needed, `MexicanHatKernel2D`
should be used instead.

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaExcY, sigmaExcX` - width parameters of the excitatory kernel
    component along the vertical and horizontal axes

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInhY, sigmaInhX` - width parameters of the inhibitory kernel
    component along the vertical and horzontal axes

-   `amplitudeInh` - amplitude of the inhibitory kernel component (the
    inhibitory component is subtracted from the excitatory one, so a
    positive value of `amplitudeInh` corresponds to actual inhibition)

-   `amplitudeGlobal` - amplitude of the global kernel component (a
    negative value must be given to create global inhibition)

-   `circularY, circularX` - flags indicating whether the convolution is
    performed in a circular fashion along each dimension; default value
    is true

-   `normalized` - flag indicating whether each local kernel component
    is normalized before scaling it with the amplitude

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

-   `amplitudeGlobal` - global interaction weight (scalar value)

-   `horizontalSum` - sum of the input over the horizontal dimension

-   `verticalSum` - sum of the input over the vertical dimension

-   `fullSum` - sum of the input over both horizontal and vertical
    dimension

#### Inputs

The `LateralInteractions2D` element must have exactly one input whose
size matches the element’s `size` parameter.
