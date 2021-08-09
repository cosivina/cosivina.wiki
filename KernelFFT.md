[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### KernelFFT

#### Description

Connective element that performs an n-dimensional convolution with a
Mexican hat kernel (difference of two Gaussians) with a global
component, using the FFT method (the kernel and the input are
transformed into Fourier space, multiplied, and the result is
transformed back). This is often faster than the direct convolution
method implemented in elements like `GaussKernel1D` or
`LateralInteractions2D`.

This element can be used for all convolutions with Gaussian kernels or
difference-of-Gaussian kernels (with or without global component). The
computational cost is the same for all of these, and depends only on
the size of the input, not the width of the kernel. It is therefore
especially suited if the kernel is large (high sigma value) relative to
the size of the input. The input may be of any dimensionality.

By default, the convolution in the FFT method is always performed in a
circular fashion along all dimensions. The element allows an emulation
of a non-circular convolution by automatically padding the input with
zeros and then cutting off the borders from the result. Note that this
can become extremely slow for higher-dimensional inputs; elements with
direct convolution should be used in these cases.

If multiple circular convolutions are to be performed on the same input, it
may be faster to perform the transformation into Fourier space via a
separate \texttt{FastFourierTransform} element, and then perform the convolution and
reverse transformation using multiple `KernelInverseFFT` elements.

The auxiliary function `switchToFFT` can be used to change classical convolution 
kernels in a simulator to FFT kernels and compare the performance of both
implementations.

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

-   `circular` (optional) - and n-dimensional vector of binary values,
    specifying for each dimension whether the convolution should be
    performed in a circular fashion (default is true for all dimensions,
    non-circular convolution can be very slow for large inputs)

-   `normalized` (optional) - a binary value specifying whether the
    Gaussian kernels are normalized (so their integral over space is
    one) before scaling with the amplitudes (default is true)

-   `paddingFactor` (optional) - scalar value determining how much
    padding is appended to the input for non-circular convolution (as a
    multiple of the larger sigma value along each dimension); larger
    values produce more complete removal of circular effects, but make
    convolution slower (default value is 5)

#### Components

-   `output` - the result of the input’s convolution with the
    interaction kernel

#### Inputs

The `KernelFFT` element must have exactly one input whose size matches
the element’s `size` parameter.
