[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### GaussStimulus3D

#### Description

A three-dimensional Gaussian.

#### Parameters

-   `size` - size of the output

-   `sigmaY`, `sigmaX`, `sigmaZ` - width parameters of the Gaussian
    function along each dimension

-   `amplitude` - strength of the Gaussian stimulus

-   `positionY`, `positionX`, `positionZ` - position of the stimulus
    center along each dimension

-   `circularY`, `circularX`, `circularZ` - binary flags indicating
    whether the stimulus is defined in a circular fashion along each
    dimension (e.g., if the stimulus is centered near the top end of the
    output, it can flow over into the bottom end and vice versa);
    default value is true

-   `normalized` - flag indicating whether the Gaussian stimulus is
    normalized before scaling it with the amplitude (for a normalized
    stimulus, the integral is one if the amplitude is one; without
    normalization, the value at the center is one if the amplitude is
    one); default value is false

#### Components

-   `output` - the Gaussian stimulus


