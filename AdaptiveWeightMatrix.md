[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### AdaptiveWeightMatrix

#### Description

Connective element that multiplies its first input with a weight matrix
*W*, and updates the weight matrix according to a Hebbian learning rule.
The output *O* is computed as

*O* = *I1* ⋅ *W*, 

where both the input *I1* and the output *O* are row vectors.

The weight matrix is updated at each position according to the rule

Δ *W*(*i*, *j*) = learningRate ⋅ *G* ⋅ [*I2*(*j*) − *W*(*i*, *j*)] ⋅ *I1*(*i*)

Here, *G* is an optional third input (scalar) that gates the learning.
*I2* is the same size as *O* and should typically be derived
from the same structure (such as a neural field) that also receives
input from the `AdaptiveWeightMatrix`. *W* is initialized as a zero
matrix.

#### Parameters

-   `size` - size of the weight matrix (input size  ×  output size)

-   `learningRate` - learning rate for weight update

#### Components

-   `output` - result of the matrix multiplication (a row vector)

-   `weights` - weight matrix

#### Inputs

The `AdaptiveWeightMatrix` element can have either two or three inputs.
The first two inputs *I1* and *I2* are processed
as described above. The optional third input *G* should be a scalar
value that scales the weight update (it may be a boolean to create a
strict gating of the weight update).
