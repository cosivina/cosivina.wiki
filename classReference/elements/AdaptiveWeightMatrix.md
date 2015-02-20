### AdaptiveWeightMatrix

#### Description

Connective element that multiplies its first input with a weight matrix
*W*, and updates the weight matrix according to a Hebbian learning rule.
The output *O* is computed as

*O* = *I*<sub>1</sub> ⋅ *W*, 

where both the input *I*<sub>1</sub> and the output *O* are row vectors.

The weight matrix is updated at each position according to the rule

Δ *W*(*i*, *j*) = learningRate ⋅ *G* ⋅ [*I*<sub>2</sub>(*j*) − *W*(*i*, *j*)] ⋅ *I*<sub>1</sub>(*i*)

Here, *G* is an optional third input (scalar) that gates the learning.
*I*<sub>2</sub> is the same size as *O* and should typically be derived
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
The first two inputs *I*<sub>1</sub> and *I*<sub>2</sub> are processed
as described above. The optional third input *G* should be a scalar
value that scales the weight update (it may be a boolean to create a
strict gating of the weight update).
