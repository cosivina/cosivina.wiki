[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LateralInteractionsShifted1D

#### Description

Connective element that performs a 1D convolution with a Mexican hat
kernel (difference of two Gaussians) with a global component. The 
center of the two Gaussian components can be shifted, e.g. to generate
moving activation peaks.

Note: The shifted kernel may not be plotted correctly by the `KernelPlot` visualization element.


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

-	`shift` - amount by which the center of Gaussian kernel components is 
	shifted relative to the center of the kernel
	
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

The `LateralInteractionsShifted1D` element must have exactly one input whose
size matches the element’s `size` parameter.
