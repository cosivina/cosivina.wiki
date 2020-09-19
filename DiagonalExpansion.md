[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### DiagonalExpansion

#### Description

Expands a one dimensional input diagonally into a square matrix. The
input must have an odd number of columns, such that the center of the
input is expanded along the main diagonal of the resulting square
matrix.

#### Parameters

-   `inputSize` - size of the one-dimensional input (must be row vector
    and the number of columns must be odd)

-   `amplitude` - scalar value that is multiplied with the input before
    expansion

#### Components

-   `output` - the scaled square matrix resulting from the expansion
    (for an input vector of size [1, 2*n* − 1], the output has size
    [*n*, *n*])


