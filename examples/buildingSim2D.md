[TOC]

Building Architectures with Two-Dimensional Fields
==================================================

In this example we will describe another simple architecture, now
including two-dimensional fields and coupling between fields of
different dimensionality. We will describe in detail how lateral
interactions are set up in two-dimensional fields and how projections
between one-dimensional and two-dimensional fields can be implemented.
The complete code can be found in the file `exampleD.m`.

Lateral Interactions in Two-Dimensional Fields
----------------------------------------------

Mathematically, the lateral interactions in two-dimensional field can be
described as a straightforward extension of the one-dimensional case:
The interaction kernel (typically a Gaussian or difference of Gaussians)
is convolved with the field output. However, since this operation is
computationally costly, it is highly desirable to optimize it as far as
possible. One particular method that we use is *linear separation* of
the kernel: If the interaction kernel can be described as a product of
two one-dimensional functions, the costly two-dimensional convolution
can be replaced by two one-dimensional convolutions. This is possible
for Gaussian interaction kernels, but not for difference-of-Gaussian
kernels (which cannot directly be described as a product of
one-dimensional functions). While in the one-dimensional case lateral
interactions with a Mexican-hat shaped kernel can be computed most
efficiently by a single convolution, for two dimensions it is more
efficient to compute the excitatory and inhibitory part separately. This
is reflected in the framework, where only pure Gaussian interaction
kernels are provided for the two-dimensional case and Mexican-hat style
interactions have to be constructed manually.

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

For the lateral interactions, we first add a Gaussian excitatory
component:

```matlab
sim.addElement(GaussKernel2D('u -> u (exc)', [100, 150], 5, 5, 20), ...
  'field u', 'output', 'field u', 'output');
```

The parameters of the `GaussKernel2D` constructor specify that it is
adjusted for a input of size `[100, 100]`, that the sigma parameter of
the Gaussian should be 5 in both dimensions, and that it has an
amplitude of 20 (additional optional parameters of the constructor were
omitted). The following arguments to the outer function `addElement`
specify that the kernel receives input from `field u` and projects back
to it, using the component `output` for both projections. The Gaussian
inhibitory component of the lateral interactions is added in the same
way, but with a negative amplitude:

```matlab
sim.addElement(GaussKernel2D('u -> u (inh)', [100, 150], 10, 10, -20), ...
  'field u', 'output', 'field u', 'output');
```

This kernel has a sigma parameter of 10 for both dimensions and an
amplitude of -20. Local projections between two-dimensional fields can
be implemented in an analogous fashion using the `GaussKernel2D` class.

If we also wish to include global interactions in the two-dimensional
field, there are two element classes available for that: The
`sumDimension` class computes the sum over an input along one or more
specified dimensions. The `sumAllDimensions` class computes sums over
all possible dimensions of a two-dimensional input, yielding three
output components: The horizontal sum, the vertical sum, and the full
sum (the former two are vectors, the last is a scalar value). Since the
computation of sums over large matrices can also be computationally
costly, it is advisable to only compute the sums that are actually
needed. In this example architecture, we will later use the sum of
`field u` along the vertical dimension as input to a one-dimensional
field, and we need the sum over both dimensions for global lateral
interactions within `field u`. We can most efficiently compute all we
need using two `sumDimension` elements: The first one sums over the
vertical dimension, the second one computes the sum of the resulting
vector over the horizontal dimension:

```matlab
sim.addElement(SumDimension('sum u (vert)', 1, [1, 150], 1.0), ...
  'field u', 'output');
sim.addElement(SumDimension('u -> u (global)', 2, [1, 1], -0.05), ...
  'sum u (vert)', 'output', 'field u', 'output');
```

We call the first new element `sum u (vert)`. The arguments of this
constructor specify that the sum should be formed along dimension 1 of
the input, that it creates an output of size `[1, 100]`, and that the
results should be scaled with a factor of `1.0` (so effectively not be
scaled at all). We do not scale the sum at this point because we want to
use for two different interactions, which will both introduce their own
scaling. This `SumDimension` element receives input from `field u`, but
does for now not project to any other elements.

The second sum is labeled `u -> u (global)`; even though it does not
technically form a direct connection from `field u` onto itself, it is
effectively providing the global component of the lateral interactions.
It computes the sum over the second dimension of its input (which is the
output of `sum u (vert)`), with the result being a scalar (size
`[1, 1]`). This sum is scaled with a factor of -0.05, specifying the
weight of the inhibitory global interactions.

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
one-dimensional output. We already implemented this above by adding
element `sum u (vert)`. The actual projection is now mediated by another
Gaussian interaction kernel (reflecting synaptic spread generally found
in biological neural systems):

```matlab
sim.addElement(GaussKernel1D('u -> w', [1, 150], 5, 0.5), ...
  'sum u (vert)', 'output', 'field w', 'output');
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
