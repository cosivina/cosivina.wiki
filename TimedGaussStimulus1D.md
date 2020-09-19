[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### TimedGaussStimulus1D

#### Description

A one-dimensional Gaussian stimulus that is active at specified periods
in simulation time.

#### Parameters

-   `size` - size of the output

-   `sigma` - width parameter of the Gaussian function

-   `amplitude` - strength of the Gaussian stimulus

-   `position` - position of the stimulus center

-   `onTimes` - *N* × 2 matrix of the form
    `[tStart1, tEnd1; ...; tStartN, tEndN]`; the stimulus is active at
    simulation time *t* if tStart_*k* <= *t* <= tEnd_*k* for any *k*

-   `circular` - flag indicating whether the stimulus is defined in a
    circular fashion (i.e., if the stimulus is centered near the left
    end of the output, it can flow over into the right end and vice
    versa); default value is true

-   `normalized` - flag indicating whether the Gaussian stimulus is
    normalized before scaling it with the amplitude (for a normalized
    stimulus, the integral is one if the amplitude is one; without
    normalization, the value at the center is one if the amplitude is
    one); default value is false

#### Components

-   `output` - the Gaussian stimulus


