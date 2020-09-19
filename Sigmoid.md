[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### Sigmoid

#### Description

Computes the sigmoid (logistic function) of an input of arbitrary size
and dimensionality. The output *O* is computed from the input *I* at
every position as

> *f*(*u*(*x*)) = 1 / ( 1 + exp( *β* *u*(*x*) ) )

with threshold *θ* and steepness parameter *β*. (Note: A logistic output
function with threshold 0 is also implemented in the `NeuralField`
class, so no separate element is required to compute the field output.)

#### Parameters

-   `size` - size of the input and output of the element

-   `beta` - steepness parameter of the logistic function

-   `theta` - threshold for the logistic function

#### Components

-   `output` - the sigmoid of the input

#### Inputs

The `Sigmoid` element must have exactly one input whose size matches the
element’s `size` parameter.
