[TOC]

Building Architectures with Two-Dimensional Fields
==================================================

In this example we will describe another simple architecture, now
including two-dimensional fields and coupling between fields of
different dimensionality. We will describe in detail how lateral
interactions are set up in two-dimensional fields and how projections
between one-dimensional and two-dimensional fields can be implemented.
The complete code can be found in the file `exampleE.m`.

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

For the lateral interactions, we add a `LateralInteractions2D` element,
which comprises an excitatory Gaussian kernel, an inhibitory Gaussian
kernel, and a homogenous component for global inhibition:

```matlab
sim.addElement(LateralInteractions2D('u -> u', [100, 150], ...
  5, 5, 20, 10, 10, 20, -0.05), ...
  'field u', 'output', 'field u', 'output');
```

The parameters of the `LateralInteractions2D` constructor specify that
it is adjusted for a input of size `[100, 150]`, and give width and
amplitude parameters for the Gaussian excitatory component, Gaussian
inhibitory component, and global component of the interaction kernel.
Note that to obtain global inhibition, the amplitude of the global
component must be set to a negative value. The following arguments to
the outer function `addElement` specify that the kernel receives input
from `field u` and projects back to it, using the component `output` for
both projections.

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
implement the lateral interactions. In these cases, you may need to
compute the sum over each dimension in a separate element when
projecting to one-dimensional fields. This can be done with the elements
`SumDimension` or `SumAllDimensions`. For instance, to obtain the
vertical sum of the two-dimensional field output, you may use the
following code:

```matlab
sim.addElement(SumDimension('sum u (vert)', 1, [1, 150], 1.0), ...
  'field u', 'output');
```

The arguments of this element’s constructor call specify that the sum
should be computed over the first dimension of the input (the vertical
dimension according to Matlab conventions), that the result will have
the size `[1, 150]`, and that the sum should be scaled with one.

As a final remark, it should be noted that computing convolutions (and
to a lesser degree sums) over large two-dimensional arrays is a costly
operation in terms of processing time. The elements for interaction
kernels over two dimensions are designed to perform this operation
efficiently. In particular, they make use of the fact that a
two-dimensional convolution with a Gaussian kernel can be separated into
two one-dimensional convolutions. Nonetheless, care should be taken when
designing architectures not to include unnecessary convolutions on large
two-dimensional arrays. In some cases, computation time may also be
reduced by re-using convolutions for multiple different projections: If
a field projects to two other fields, and the same kernel width is used
in both projections, this can be realized by having a single convolution
operation and then scaling the result to obtain the inputs to the two
target fields.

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
one-dimensional output. As mentioned above, this summing operation is
already performed by the `LateralInteractions2D` element (and can
alternatively be performed explicitly with a summation element). The
actual projection is now mediated by another Gaussian interaction kernel
(reflecting synaptic spread generally found in biological neural
systems):

```matlab
sim.addElement(GaussKernel1D('u -> w', [1, 150], 5, 0.5), ...
  'u -> u', 'verticalSum', 'field w', 'output');
```

The interaction kernel is one-dimensional, with the size parameter
matched to `field w`. This is the case because the output of `field u`
is already reduced to one dimension by the summing operation before the
interaction kernel is applied. The kernel sigma is set to five, the
amplitude of the projection to 0.25. Note that the amplitude for such
projections from higher- to lower-dimensional fields should typically be
chosen rather small, because the summing operation will yield local
amplitudes much larger than the output of a one-dimensional field.

The reverse projection is likewise mediated by a Gaussian interaction
kernel. In this case, we begin with the convolution, and then expand the
result:

```matlab
sim.addElement(GaussKernel1D('w -> u', [1, 150], 5, 5), ...
  'field w', 'output');
sim.addElement(ExpandDimension2D('expand w -> u', 1, [100, 150]), ...
  'w -> u', 'output', 'field u', 'output');
```

We again use a one-dimensional convolution kernel with size `[1, 150]`,
which receives input from `field w`. This convolution does initially not
project to any other elements, the projection to `field u` is only added
in the next step. In this step, an `ExpandDimension2D` element is added
to scale the result of the convolution up to the size of `field u`. The
element, labeled `expand w -> u`, receives as input the `output`
component of `w -> u`, and expands it along dimension 1 to a size of
`[100, 150]`. To do that, it vertically fills a matrix of the specified
size with copies of the input vector. For expansion along the second
dimension, the `ExpandDimension2D` would also rotate the input
appropriately.

In the script for this example, we then run the simulator and plot the
activations at two points in time. The simulator effectively performs a
selection decision between two stimuli in `field u`, which is biased by
subthreshold input to `field w` through the bidirectional coupling
between the fields.
