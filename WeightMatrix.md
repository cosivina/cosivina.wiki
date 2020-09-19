[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### WeightMatrix

#### Description

Connective element that computes its output *O* by multiplying its input
*I* (a row vector) with a weight matrix:

*O* = *I* ⋅ *W*

The weight matrix should be specified in the constructor call and
determines the size of the expected input and the produced output. For
and input of size [1, *N*] and an desired output of size [1, *M*], the
weight matrix must have the size [*N*, *M*].

#### Parameters

-   `size` - size of the output

-   `weights` - weight matrix

#### Components

-   `output` - result of the matrix multiplication (a row vector)

#### Inputs

The `WeightMatrix` element must have exactly one input, a row vector
whose length matches the number of rows in the weight matrix.
