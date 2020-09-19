[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### TimedGaussStimulus2D

#### Description

A two-dimensional Gaussian stimulus that is active at specified periods
in simulation time.

#### Parameters

-   `size` - size of the output

-   `sigmaY` - width parameter of the Gaussian function along the
    vertical axis

-   `sigmaX` - width parameter of the Gaussian function along the
    horizontal axis

-   `amplitude` - strength of the Gaussian stimulus

-   `positionY` - vertical position of the stimulus center

-   `positionX` - horizontal position of the stimulus center

-   `onTimes` - *N* × 2 matrix of the form
    `[tStart1, tEnd1; ...; tStartN, tEndN]`; the stimulus is active at
    simulation time *t* if tStart_*k* <= *t* <= tEnd_*k* for any *k*

-   `circularY` - flag indicating whether the stimulus is defined in a
    circular fashion in the vertical dimension (i.e., if the stimulus is
    center near the top end of the output, it can flow over into the
    bottom end and vice versa); default value is true

-   `circularX` - flag indicating whether the stimulus is defined in a
    circular fashion in the horizontal dimension; default value is true

-   `normalized` - flag indicating whether the Gaussian stimulus is
    normalized before scaling it with the amplitude (for a normalized
    stimulus, the integral is one if the amplitude is one; without
    normalization, the value at the center is one if the amplitude is
    one); default value is false

#### Components

-   `output` - the Gaussian stimulus


