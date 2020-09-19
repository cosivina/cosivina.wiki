[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### HalfWaveRectification

#### Description

Element that applies a positive half-wave rectification to the input
*x*:

> *O*(*x*) = *x* if *x* > 0, otherwise *O*(*x*) = 0

This can be used as an alternative, non-saturating output function for
neural fields or nodes.

#### Parameters

-   `size` - size of the input and output of the element

#### Components

-   `output` - the half-wave rectified input

#### Inputs

The `HalfWaveRectification` element takes exactly one input whose size
matches the element’s `size` parameter.
