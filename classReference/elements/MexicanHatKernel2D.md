### MexicanHatKernel2D

#### Description

Convolves the input with a sum of two two-dimensional Gaussian interaction kernels. The element can be used in particular to implement an interaction pattern of local excitation and surround
inhibition (”mexican hat”). The convolution is internally performed separately along the two-dimensions for better performance.

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaExcY`, `sigmaExcX` - width parameters of the excitatory kernel component along the vertical and horizontal axis, respectively

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInhY`, `sigmaInhX` - width parameter of the inhibitory kernel component along the vertical and horizontal axis, respectively

-   `amplitudeInh` - amplitude of the inhibitory kernel component (the
    inhibitory component is subtracted from the excitatory one, so a
    positive value of `amplitudeInh` corresponds to actual inhibition)

-   `circularY`, `circularX` - flags indicating whether the convolution is
    performed in a circular fashion along the vertical and the horizontal axis, respectively;
    default value is true for both

-   `normalized` - flag indicating whether each kernel component is
    normalized before scaling it with the amplitude; default value is
    true

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Inputs

The `MexicanHatKernel2D` must have exactly one input whose size matches
the element’s `size` parameter.
