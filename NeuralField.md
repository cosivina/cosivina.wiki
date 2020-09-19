[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### NeuralField

#### Description

A dynamic neural field of any size and dimensionality, or a set of
dynamic nodes. In each step, the field activation *u*(*x*) is updated
according to the Amari equation, using the sum of all inputs *I*(*x*),
and the field output *f*(*u*(*x*)) is computed from the activation via a
sigmoid function:

> *τ* d*u*/d*t* (*x*) = -*u*(*x*) + *h* + *I*(*x*)  
> *f*(*u*(*x*)) = 1 / ( 1 + exp( *β* *u*(*x*) ) )

Lateral interactions in the field have to be implemented by separate
connective elements that receive input from the field and project back
to it.

#### Parameters

-   `size` - size of the field (determines the size of the three
    components listed below)

-   `tau` - time constant of the field

-   `h` - field resting level

-   `beta` - steepness parameter of the sigmoid output function

#### Components

-   `activation` - field activation

-   `output` - field output (sigmoid of the activation)

(Note: The component `input` that existed for this element in version
1.0 has been removed to improve performance.)

#### Inputs

The `NeuralField` may have an arbitrary number of inputs, which have to
be either scalar or have the same size as the field.
