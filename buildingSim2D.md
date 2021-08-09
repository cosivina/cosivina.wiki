[Home](Home)  
[Tutorials and Examples](examples)  

Building Architectures with Two-Dimensional Fields
==================================================

[buildingSim2D]

In this example we will describe another simple architecture, now
including two-dimensional fields and coupling between fields of
different dimensionality. We will describe in detail how lateral
interactions are set up in two-dimensional fields and how projections
between one-dimensional and two-dimensional fields can be implemented.
The complete code can be found in the file `exampleE.m`. Additional
examples of combining fields of different dimensionality can be found in
the files `launcherCoupling`, `launcherCoupling3D`, and
`launcherTransformation`.

Fields, Inputs, and Lateral Interactions
----------------------------------------

We create an architecture and add a two-dimensional field with the
following commands:

```matlab
sim = Simulator();
sim.addElement(NeuralField('field u', [100, 150], 10, -5, 4));
```

The class `NeuralField` is the same as the one used for one-dimensional
fields, the dimensionality is determined by the `size` parameter, which
is set to `[100, 150]` here. We add two-dimensional Gaussian stimuli
(that have the same size as the field and feed into it) so that we can
create some localized activation in the field:

```matlab
sim.addElement(GaussStimulus2D('stim u1', [100, 150], 5, 5, 8, 30, 50), ...
  [], [], 'field u');
sim.addElement(GaussStimulus2D('stim u2', [100, 150], 5, 5, 8, 70, 100), ...
  [], [], 'field u');
```

The lateral interactions in the two-dimensional field are realized as a
convolution with an interaction kernel over the two-dimensional feature
space, analogous to the one-dimensional case. Computing convolutions
over two-dimensional fields (or fields of higher dimensionality) is
computationally costly, and some care should be taken when designing
architectures to avoid excessive computation time. There are two
different implementations of the convolution available: The one used in
most elements (such as `GaussKernel2D` and `LateralInteractions3D`) is
to split up the kernel into one-dimensional components and perform the
convolution separately along each dimension. The second implementation
is realized in `KernelFFT`, which builds on the fact that a convolution
can be described as an element-wise multiplication in Fourier space, and
which uses the Fast Fourier Transformation (FFT) implemented in Matlab.
The `KernelFFT` element can be used for all the types of convolutions
provided in the other elements (Gaussian kernel and difference of
Gaussians with or without global inhibition), and for any dimensionality
of the kernel.

Which of these implementations is faster depends on the details of the
model. The computation cost of the FFT approach is independent of kernel
size and type (Gaussian or difference of Gaussians), and depends only on
the size of the field. It is inherently performed in a circular fashion;
a non-circular convolution can be emulated, but can be very slow. The
standard approach is faster for non-circular convolutions with small
interaction kernels. Here, we will use the FFT approach. The lateral
interactions for `field u` are then specified as follows:

```matlab
sim.addElement(KernelFFT('u -> u', [100, 150], ...
  [5, 5], 20, [10, 10], 20, -0.05), ...
  'field u', 'output', 'field u', 'output');
```

The parameters of the `KernelFFT` constructor specify that it is
adjusted for an input of size `[100, 150]`, and give width and amplitude
parameters for the Gaussian excitatory component, Gaussian inhibitory
component, and global component of the interaction kernel. The width
parameters are given as vectors, with one entry for each dimension of
the input space. Note that to obtain global inhibition, the amplitude of
the global component must be set to a negative value. The following
arguments to the outer function `addElement` specify that the kernel
receives input from `field u` and projects back to it, using the
component `output` for both projections.

Alternatively, we could use an element of class `LateralInteractions2D`
to obtain the exact same pattern of lateral interactions:

```matlab
sim.addElement(LateralInteractions2D('u -> u', [100, 150], ...
  5, 5, 20, 10, 10, 20, -0.05), ...
  'field u', 'output', 'field u', 'output');
```

Note that the `LateralInteractions2D` element also provides the sums
over the different dimensions of the input as additional components
`horizontalSum`, `verticalSum`, and `globalSum`. The summation over the
input is needed to compute the global interactions efficiently, but they
can also be used for projections to one-dimensional fields, as described
below. (Technically, the element would not need to compute both
horizontal and vertical sum for the global interactions, but both are
provided for symmetry).

If you do not need the full interaction pattern of local excitation,
local surround inhibition, and global inhibition in your model, you may
use either the `GaussKernel2D` or `MexicanHatKernel2D` elements to
implement the lateral interactions.

Projections between Fields of Different Dimensionality
------------------------------------------------------

To describe the typical mechanisms for projections between one- and
two-dimensional fields, we first add a one-dimensional field to the
architecture. We assume that this field is defined over the same space
that forms the second (horizontal) dimension of `field u`. We call this
field `field w`:

```matlab
sim.addElement(NeuralField('field w', [1, 150], 10, -5, 4));
```

We further include lateral interactions for this field and a Gaussian
stimulus:

```matlab
sim.addElement(...
  LateralInteractions1D('w -> w', [1, 150], 5, 15, 12.5, 15, 0, true), ...
  'field w', 'output', 'field w', 'output');
sim.addElement(GaussStimulus1D('stim w1', [1, 150], 5, 3, 50, true), ...
  [], [], 'field w', 'output');
```

We now want to implement a projection from `field u` to `field w`. Since
the vertical dimension of `field u` has no correspondence in `field w`,
`field u` is summed over this dimension first, yielding a
one-dimensional output. To this end, we add an element of class
`SumDimension` as follows:

```matlab
sim.addElement(SumDimension('sum u', 1, [1, 150]), 'field u', 'output');
```

We specify in the parameters that the element should compute the sum
over the first (vertical) dimension of its input, and that the result is
a vector of size `[1, 150]`. The actual projection to `field w` is now
mediated by another Gaussian interaction kernel (reflecting synaptic
spread generally found in biological neural systems):

```matlab
sim.addElement(GaussKernel1D('u -> w', [1, 150], 5, 0.5), ...
  'sum u', 'output', 'field w', 'output');
```

The interaction kernel is one-dimensional, with the size parameter
matched to `field w`. This is the case because the output of `field u`
is already reduced to one dimension by the summing operation before the
interaction kernel is applied. The kernel sigma is set to five, the
amplitude of the projection to 0.5. Note that the amplitude for such
projections from higher- to lower-dimensional fields should typically be
chosen rather small, because the summing operation will yield local
amplitudes much larger than the output of a one-dimensional field.

The reverse projection is likewise mediated by a Gaussian interaction kernel, which is implemented as another `GaussKernel1D` element with size `[1, 150]`, receiving input from `field w`:

```matlab
sim.addElement(GaussKernel1D('w -> u', [1, 150], 5, 5), ...
  'field w', 'output', 'field u', 'output');
```

In this case, we can project the result directly to `field u`, because the field already has the correct orientation (one-dimensional fields are by default treated as horizontal, and the feature space of this field corresponds to the horizontal dimension of `field u`). Earlier versions of Matlab required matrices to have the same size to be added, and this would be achieved by an additional `ExpandDimension2D` element in the architecture, but this expansion is now done automatically. 

If we wanted to project from a one-dimensional (horizontal) field to the vertical feature dimension of the two-dimensional field, we would introduce an additional \texttt{Transpose} element after the convolution:

```matlab
sim.addElement(GaussKernel1D('v -> u', [1, 100], 5, 5), ...
  'field v', 'output');
sim.addElement(Transpose('transpose v -> u', [100, 1]), ...
  'v -> u', 'output', 'field u', 'output');
```

Here, we do not define a target element when adding the `GaussKernel1D`, but instead specify in the `Transpose` element that it receives input from the kernel and then projects it to `field u` after transposing it (changing it from a row vector to a column vector). Note that here, the size of the one-dimensional field and the subsequent operations must match the vertical dimension of \texttt{field u}.
For more general transformations of a component's shape that cannot be achieved with a simple transposition, there is the generic element `ExpandDimension` with additional parameters.

In the script for this example, we then run the simulator and plot the
activations at two points in time. The simulator effectively performs a
selection decision between two stimuli in `field u`, which is biased by
subthreshold input to `field w` through the bidirectional coupling
between the fields.

