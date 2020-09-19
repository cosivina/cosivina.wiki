[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LateralInteractions1D

#### Description

Combines a Mexican-hat style convolution kernel with a global
interaction component (in which the sum of the input is computed, scaled
with a constant factor and globally added to the output). This class
offers a compact form to add the full lateral interactions typically
used in DNFs to a model. If no global interactions are needed,
`MexicanHatKernel1D` should be used instead.

#### Parameters

-   `size` - size of the input and output of the element

-   `sigmaExc` - width parameter of the excitatory kernel component

-   `amplitudeExc` - amplitude of the excitatory kernel component

-   `sigmaInh` - width parameter of the inhibitory kernel component

-   `amplitudeInh` - amplitude of the inhibitory kernel component (the
    inhibitory component is subtracted from the excitatory one, so a
    positive value of `amplitudeInh` corresponds to actual inhibition)

-   `amplitudeGlobal` - amplitude of the global kernel component (a
    negative value must be given to create global inhibition)

-   `circular` - flag indicating whether the convolution is performed in
    a circular fashion; default value is true

-   `normalized` - flag indicating whether each local kernel component
    is normalized before scaling it with the amplitude

-   `cutoffFactor` - sets the cutoff factor for the kernel (see
    `GaussKernel1D`); default value is 5

#### Components

-   `output` - result of the input’s convolution with the interaction
    kernel

-   `kernel` - local interaction kernel (sum of scaled excitatory and
    inhibitory components)

-   `amplitudeGlobal` - global interaction weight (scalar value)

-   `fullSum` - sum of the input over the horizontal dimension

#### Inputs

The `LateralInteractions1D` element must have exactly one input whose
size matches the element’s `size` parameter.
