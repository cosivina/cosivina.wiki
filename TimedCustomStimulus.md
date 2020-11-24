[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### TimedCustomStimulus

#### Description

A freely defined stimulus pattern of arbitrary dimensionality, which is
active at specified periods in simulation time (and zero otherwise). The
full stimulus pattern is specified directly as a parameter. (Note that
this can lead to large parameter files as the whole pattern needs to be
stored.)

#### Parameters

-   `stimulusPattern` - the full stimulus pattern

-   `onTimes` - *N* × 2 matrix of the form
    `[tStart1, tEnd1; ...; tStartN, tEndN]`; the stimulus is active at
    simulation time *t* if tStart_*k* <= *t* <= tEnd_*k* for any *k*
    
-   `size` - size of the output (note: this parameter is not used in the
    constructor, since it can be determined from the stimulus pattern)

#### Components

-   `output` - the custom stimulus pattern


