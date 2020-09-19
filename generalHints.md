[Home](Home)  
[Tutorials and Examples](examples)  

General Hints for Efficient DNF Architectures
=============================================

Connecting Fields of Different Dimensionality
---------------------------------------------

When connecting a higher-dimensional and lower-dimensional field, all
computationally costly operations – such as convolutions – should be
performed in the lower dimensional space whenever possible. This means:

-   When projecting from a 2D field to a 1D field, one should first
    compute the sum over the 2D field’s output, and then apply the
    convolution (or other operation) to this sum.

-   When projecting from a 1D field to a 2D field, one should first
    perform the convolution on the output of the 1D field, and then
    expand the result of this convolution to two dimensions.

Scaling and Re-using Operations
-------------------------------

Many connective elements have an `amplitude` parameters that scales the
output of that element (this is the case for all elements that are
expected to be used for direct connections between fields). If you need
to have the output of an element without `amplitude` parameter scaled,
you can do so by feeding it to an element of class `ScaleInput`.

The `ScaleInput` element may also be employed for re-using other
elements in multiple projections: Assume for instance that you have a
two-dimensional field that should have an excitatory projection to
itself and to one other two-dimensional field, both mediated by Gaussian
kernels. If the Gaussian for the two projections should have the same
width, it is considerably more efficient to perform the convolution only
once, and then scale the result twice for the different projections. The
amplitude of the Gaussian kernel itself should then be set to 1.0, so
that the amplitudes of the `ScaleInput` elements directly reflect the
amplitude of the respective projection.

Order of Elements
-----------------

The `step` function of the elements in a `Simulator` object is called in
the order that the elements were added to the object. This order may
affect the exact behavior of the whole dynamical system (although the
numerical differences in each step will be small for reasonable step
sizes). We suggest the following standard for element order:

-   all external stimuli

-   all connective elements between the stimuli and the fields (if
    connective elements are set up in a chain, the elements of that
    chain should be added in descending order)

-   all dynamic elements (neural fields and memory traces)

-   all connective elements between fields (in descending order for
    chains of connective elements)


