### TimedCustomStimulus

#### Description

A freely defined stimulus pattern of arbitrary dimensionality, which is
active at specified periods in simulation time (and zero otherwise). The
full stimulus pattern is specified directly as a parameter. (Note that
this can lead to large parameter files as the whole pattern needs to be
stored.)

#### Parameters

-   `size` - size of the output

-   `pattern` - the full stimulus pattern (matching the `size`
    parameter)

-   `onTimes` - Nx2 matrix of the form
    `[tStart1, tEnd1; ...; tStartN, tEndN]`; the stimulus is active at
    simulation time *t* if
    *t**S**t**a**r**t*<sub>*k*</sub> \<  = *t* \<  = *t**E**n**d*<sub>*k*</sub>
    for any *k*

#### Components

-   `output` - the custom stimulus pattern


