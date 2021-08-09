[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### FastFourierTransform

#### Description

Element that transforms an input into Fourier space, producing an output of
the same size. The input may be of any dimensionality. The transformation is
typically used when multiple independent convolutions (all in circular
space) are to be performed on the input via the FFT method, with the output
of this element serving as input to multiple `KernelInverseFFT` elements. If
only a single convolution is to be performed, a `KernelFFT` element can be
used instead to perform the whole operation.

#### Parameters

-   `size` - size of input and output of the transformation (an n-element
    vector for n-dimensional input)

#### Components

-   `output` - the result of the transformation into Fourier space

#### Inputs

The `FastFourierTransform` element must have exactly one input whose size matches
the element’s `size` parameter.
