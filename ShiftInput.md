[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ShiftInput

#### Description

Shifts an input array by a specified value along the horizontal and/or
vertical axis.

#### Parameters

-   `size` - size of the input and output of the element

-   `shiftValue` - a two-element integer vector specifying the value by
    which the input is shifted along the first (vertical) and second
    (horizontal) dimension

-   `amplitude` - scalar value that is multiplied with the shifted input

-   `circular` - flag indicating whether the shift should be performed
    circularly

-   `fillValue` - value with which those parts of the output array are
    filled that are not occupied by the shifted input (for non-circular
    shifts)

#### Components

-   `output` - the result of shift and scaling operations

#### Inputs

The `ShiftInput` element must have exactly one input whose size matches
the element’s `size` parameter.
