[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LateralInteractionsDiscrete

#### Description

Element to mediate lateral interactions within a set of discrete dynamic
nodes. It comprises purely local interactions (typically
self-excitation), computed by scaling each entry in the input vector
with the parameter `amplitudeExc`, and purely global interactions
(typically global inhibition), computed by scaling the sum over all
input entries with the parameter `amplitudeGlobal`.

#### Parameters

-   `size` - size of the input and output of the element

-   `amplitudeExc` - amplitude of the local interactions

-   `amplitudeGlobal` - amplitude of the global interactions (a negative
    value must be given to create global inhibition)

#### Components

-   `output` - result of the weighting operation

-   `amplitudeExc` - amplitude of local interactions

-   `amplitudeGlobal` - amplitude of global interactions

#### Inputs

The `LateralInteractionsDiscrete` element must have exactly one input
whose size matches the element’s `size` parameter.
