[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### KernelInverseFFT

#### Description

Element to perform a convolution in Fourier space on an input that is
already transformed into Fourier space. The element implements an
n-dimensional circular convolution with a Mexican hat kernel (difference of
two Gaussians) with a global component.

This element should typically be used in combination with a separate
`FastFourierTransform` element when multiple independent convolutions are to be
performed on the same input, to avoid the same FFT transformation to be
executed repeatedly. If only a single convolution is to be performed (or if
a non-circular convolution is required), both operations can be performed by
a single `KernelFFT` element (see documentation of that element for properties
and advantages of the FFT method for convolutions).

#### Parameters

-   `size` - size of input and output of the convolution (an n-element
    vector for n-dimensional input)

-   `sigmaExc` - an n-dimensional vector specifying the width of the
    excitatory Gaussian component in the n dimensions

-   `amplitudeExc` - a scalar value specifying the strength of the
    excitatory Gaussian component

-   `sigmaInh` (optional) - an n-dimensional vector specifying the width
    of the inhibitory Gaussian component in the n dimensions

-   `amplitudeInh` (optional) - a scalar value specifying the strength
    of the inhibitory Gaussian component (larger positive value creates
    stronger inhibition; default is zero)

-   `amplitudeGlobal` (optional) - a global (constant) component of the
    interaction kernel; set to negative value to obtain global
    inhibition (default is zero)

-   `normalized` (optional) - a binary value specifying whether the
    Gaussian kernels are normalized (so their integral over space is
    one) before scaling with the amplitudes (default is true)

#### Components

-   `output` - the result of the input’s convolution with the
    interaction kernel

#### Inputs

The `KernelInverseFFT` element must have exactly one input whose size matches
the element’s `size` parameter.
