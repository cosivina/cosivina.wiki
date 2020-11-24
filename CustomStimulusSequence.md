[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### CustomStimulusSequnce

#### Description

A sequence of freely defined one- or two-dimensional stimulus patterns.
Each pattern becomes active at a specified start time and remains active
until it is replaced by the next pattern. If you want the last pattern
to be turned off at a specified time, add an additional zero pattern to
the end of the sequence. The full stimulus patterns are specified
directly as a parameter. (Note that this can lead to large parameter
files as the whole pattern needs to be stored.)

#### Parameters

-   `stimulusPatterns` - matrix of custom stimulus patterns, either a
    [*K* × *N*] matrix of *K* one-dimensional stimuli with size *N*, or
    a [*M* × *N* × *K*] matrix of *K* two-dimensional stimuli with size
    [*M* × *N*]

-   `startTimes` - optional vector of start times for the specified
    stimuli; the index of the active stimulus at simulation time *t* is
    determined as
    max(*i* | *t* >= startTimes_*i*); values
    in startTimes must be monotonically increasing; if not specified,
    startTimes will be set to 1: *K*

-   `stimulusSize` - size of each stimulus pattern (note: this parameter
    is not used in the constructor, since it can be determined from the 
    stimulus pattern)

#### Components

-   `output` - the custom stimulus pattern at the current simulation time
