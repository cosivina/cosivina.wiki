### MexicanHatKernel1D

#### Description

Connective element that computes self-excitation and global inhibition
as typical lateral interaction pattern for sets of discrete nodes.
The output is computed as amplitudeExc * input + amplitudeGlobal *
sum(input), where the sum is taken over all dimensions of the input.

#### Parameters

-   `size` - size of input and output (may be of any dimensionality)

-   `amplitudeExc` - amplitude of self-excitation

-   `amplitudeGlobal` - amplitude of global component (set to a negative value to obtain global inhibition)


#### Inputs

The `LateralInteractionsDiscrete` element must have exactly one input whose size matches
the element’s `size` parameter.
