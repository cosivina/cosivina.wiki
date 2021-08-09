[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ExpandDimension2D

#### Description

Expands a one-dimensional input along a specified axis to form a
two-dimensional array.

Note: In more recent versions of Matlab, it is no longer necessary for
matrices to have the same size in order to be added; they only need to have
compatible sizes and are automatically expanded as necessary. As a
consequence of this, `ExpandDimension2D` elements can often be omitted or
replaced with a faster `Transpose` element.

#### Parameters

-   `expandDimension` - dimension along which the input is to be
    expanded (1 for vertical, 2 for horizontal; the input is always
    transposed in such a way that it runs along the dimension that is
    expanded)

-   `size` - size of the element’s output (after expansion)

#### Components

-   `output` - result of the expansion of the input

#### Inputs

The `ExpandDimension2D` element must have exactly one input. After
expanding along the specified dimension, its size must match the
element’s `size` parameter. The orientation of the input is not
relevant.
