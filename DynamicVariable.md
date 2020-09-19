[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### DynamicVariable

#### Description

A matrix of dynamic variables. The summed input is interpreted as a rate
of change, which is scaled with a time constant to change the state of
the dynamic variables. The dynamic variables behave like a field or set
of dynamic nodes without a resting level, that is in the absence of
external input they simply maintain their state.

#### Parameters

-   `size` - size of the matrix of dynamic variables

-   `tau` - time constant

-   `initialState` - state of the dynamic variables at initialization

#### Components

-   `state` - current state of the dynamic variables

-   `initialState` - state of the dynamic variables at initialization

#### Inputs

The `DynamicVariable` may have an arbitrary number of inputs, which have
to be either scalar or match the element’s `size` parameter.
