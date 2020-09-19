[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### AttractorDynamics

#### Description

Forms a one-dimensional dynamical system from a space-coded input and
determines the rate of change for a given state of the system. The
dynamical system is defined by scaling shifted sigmoid functions with
the space-coded input, producing attractors in regions of high input.

#### Parameters

-   `size` - size of the one-dimensional space-coded input

-   `amplitude` - amplitude or scaling factor for the output

#### Components

-   `phiDot` - rate of change for the given state of the dynamical
    system

-   `phiDotAll` - vector of the same size of the input, giving the rate
    of change for all possible states of the dynamical system

#### Inputs

The `AttractorDynamics` element takes exactly two inputs: The first is a
one-dimensional space code whose size matches the element’s `size`
parameter, the second is a scalar value that specifies the current state
of the dynamical system.
