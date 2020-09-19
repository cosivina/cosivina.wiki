[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ScalarToGaussian

#### Description

Creates a one-dimensional Gaussian output pattern centered on a scalar
input value. The input value can be scaled and an offset added to map
the value range of the scalar to the desired range in the output (the
full output has the range `[1, size(2)]`). Note: The difference to the
element `GaussStimulus1D` is that `ScalarToGaussian` receives an input
and is updated in every step, whereas in `GaussStimulus1D` the position
of the Gaussian is determined by a parameter and the output is only
updated if that parameter is changed.

#### Parameters

-   `size` - size of the output

-   `inputScale` - scale for the input value; the center of the Gaussian
    is determined as `position = inputScale * input + inputOffset`

-   `inputOffset` - constant offset for the input value, see above

-   `sigma` - width parameter of the Gaussian

-   `amplitude` - strength of the Gaussian

-   `circular` - flag indicating whether the output is defined in a
    circular fashion (i.e., if the Gaussian is centered near the left
    end of the output, it can flow over into the right end and vice
    versa); default value is true

-   `normalized` - flag indicating whether the Gaussian output is
    normalized before scaling it with the amplitude (for a normalized
    Gaussian, the integral is one if the amplitude is one; without
    normalization, the value at the center is one if the amplitude is
    one); default value is false

#### Components

-   `output` - the Gaussian pattern

-   `position` - the center of the Gaussian (the scaled input with
    offset added)

#### Inputs

The `ScalarToGaussian` element takes exactly one input, a scalar value
that determines the center of the Gaussian.
