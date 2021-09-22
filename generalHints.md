[Home](Home)  
[Tutorials and Examples](examples)  

General Hints for Efficient DNF Architectures
=============================================

Debugging and optimization
--------------------------

If a simulation does not run or aborts with an error, the debugging methods of the `Simulator` class can be used to identify the problem (in addition to built-in debugging tools in Matlab, such as `dbstop`). The functions `tryInit` and `tryStep` will report which element caused the error, and provide details about the inputs for that element. Typical causes of errors are size mismatches between elements or missing inputs for connective elements.

To help with optimization, the `Simulator` class also provides the methods `stepWithTimer` and `runWithTimer`, which provide measures of computation times for each individual element. Optimization can then be focused on the elements with the highest computation times.

Connecting Fields of Different Dimensionality
---------------------------------------------

When connecting a higher-dimensional and lower-dimensional field, all
computationally costly operations – such as convolutions – should be
performed in the lower dimensional space whenever possible. This means:

-   When projecting from a 2D field to a 1D field, one should first
    compute the sum over the 2D field’s output, and then apply the
    convolution (or other operation) to this sum.

-	When projecting from a 1D field to a 2D field, one should perform 
	the convolution on the output of the 1D field, and then reshape or 
	expand the result of this convolution as required.
	
Note that in more recent versions of Matlab, it is no longer necessary for matrices to have the same size in order to be added; they only need to have compatible sizes and are automatically expanded as necessary. Therefore, it is typically not necessary to expand inputs from lower- to higher-dimensional fields. In the case of 1D inputs to 2D fields, they can either be fed directly into the target field, or be reshaped using the `Transpose` element. For higher-dimensional cases, the `ExpandDimension` element can be used to reshape the input without explicitly expanding it.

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

Direct vs FFT convolution
-------------------------

The convolution operation is often the most computationally costly part of running neural field simulations. There are two different implementations, namely direct convolution and FFT method (transforming input and kernel into Fourier space, multiplying them, and transforming the result back). For the former, the computational cost depends on the width of the convolution kernel, and circular boundary conditions add to the cost. For the latter, the cost only depends on the size of the input, and circular boundary conditions are the default, while linear boundary conditions are costly to emulate. Generally, the FFT method tends to have an advantage for higher-dimensional fields.

There are two ways to perform the convolution via the FFT method in cosivina: The element `KernelFFT` performs the whole operation in a single step (transformation to Fourier space, multiplication with transformed kernel, and reverse transformation). Alternatively, the operation can be separated into two steps by chaining a `FastFourierTransform` element (performing the transformation into Fourier space) and a `KernelInverseFFT` element (performs multiplication with kernel and reverse transformation). The latter may be more efficient if multiple convolutions have to be performed on the same output, since in that case a single `FastFourierTransform` element can provide input to multiple `KernelInverseFFT` elements, avoiding a repetition of the forward transformtion. Note that this latter method is only supported for circular convolutions.

The auxiliary function `switchToFFT` is supplied to test whether switching from direct convolutions to the FFT method saves computation time. It replaces each `GaussKernel`, `MexicanHatKernel` and `LateralInteractions` element (of any dimensionality) with a matched `KernelFFT` or `KernelInverseFFT` element, preserving the behavior of the architecture, and measures whether this improves performance.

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


