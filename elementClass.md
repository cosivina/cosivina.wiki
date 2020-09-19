[Home](Home)  
[Structure of the Framework](frameworkStructure)  

Element Class
=============

Different types of elements (like neural fields, lateral interactions,
and projections between fields) are implemented as different classes in
the DNF framework. These classes are all derived from the abstract
superclass `Element`, which defines a common structure for all elements.

Common Properties
-----------------

### parameters

When we talk about the *parameters* of a class, we refer to a certain
subset of its properties (class variables) which together fully define
the behavior of an element. Each element class contains as one
(constant) property a struct named `parameters`. This struct contains
the names of all parameters of the element together with information
about whether they may be changed during a simulation. It is important
to note that this struct does not contain the parameter values
themselves. Instead, it only provides the information which parameters
the element has and how they behave, which is important e.g. to
automatically generate GUI panels that allow manipulation of parameters
online. The parameter values themselves are stored in individual
properties of the element class.

For instance, for the class `NeuralField`, the `parameters` struct has
the following form:

```text
>> NeuralField.parameters
ans = 
	size: 0
	 tau: 1
	   h: 1
	beta: 1
```

This tells us that the elements of this class have four parameters,
namely `size`, `tau`, `h` and `beta`. The integers following the
parameter names inform us whether the parameter may be changed online
(see [expansion/elements](../expansions/elements) for details). If we create an object of
this class, we get a list of its properties:

```text
>> nf = NeuralField
ans = 
  NeuralField handle
  Properties:
				parameters: [1x1 struct]
				components: {'input'  'activation'  'output'  'h'}
	defaultOutputComponent: 'output'
					  size: [1 1]
					   tau: 10
						 h: -5
					  beta: 4
					 input: []
				activation: []
					output: []
					 label: ''
				   nInputs: 0
			 inputElements: {}
		   inputComponents: {}
```

We see that the four parameters listed above now appear as properties of
the object, among others. Their values are the actual parameter values
(e.g. `h = -5`), in this case the default values assigned to them by the
class constructor.

### components

A second subset of properties is called *components*. These vectors or
matrices contain the state of the element during the simulation (for
example, the current activation distribution of a neural field) or the
results of the computation performed by an element in every simulation
step (for example, the convolution of an input with an interaction
kernel). These components can serve as inputs for other elements or be
plotted in a GUI’s visualizations. Analogously to the parameters, there
is a single constant property `components` in each class. We can view it
without actually creating an object of the class:

```text
>> NeuralField.components
ans = 
  'input'  'activation'  'output'  'h'
```

This property lists all of the class’s components as a cell of strings.

As shown in this listing, the `NeuralField` class has the components
`input`, `activation`, `output`, and `h`. (Note that a single property
can serve as both a parameter and a component, as is the case here for
the resting level `h`.) The components are typically created as empty
matrices in the element constructor and then brought to their correct
size during the initialization (see below).

In addition to the `component` property, each element furthermore has a
property `defaultOutputComponent`. This string gives the name of the
property that is used as the default when projecting from that element
to other elements. For most elements, including the `NeuralField` class,
the name of this component is simply `output`:

```text
>> NeuralField.defaultOutputComponent
ans =
  output
```

### label

Each element that is added to the architecture in a `Simulator` object
must have a unique label. A valid label can be any non-empty character
string. The label is used to refer to this element in the simulator,
e.g. when specifying the connectivity between elements or accessing an
element for analysis or parameter changes.

Methods
-------

### init

The `init` method initializes the element. After initialization, all
components of the elements are created as vectors or matrices of the
correct size (filled either with zeros or with appropriate values), so
that they can serve as valid inputs for other elements. The `init`
method furthermore performs all preparatory computations and may prepare
internal data structures for the `step` method to be executed. For
certain elements, it also opens a connection to hardware or interfaces
to other programs.

### step

The method `step(time, deltaT)` performs one simulation step (Euler
step) at a simulation time given by the first argument and of a duration
given by the second argument. It fetches input from other elements and
updates the element’s components as applicable. Note: The arguments
`time` and `deltaT` are in practice only used by a small subset of
element classes, and ignored in the step functions of other classes.

### close

The `close` method disconnects the element from hardware or external
interfaces. In pure simulation settings, use of this method is generally
not necessary. In these cases, calling this method has no effect.

### copy

The `copy` method creates a shallow copy of
an element. The method is inherited from `matlab.mixin.Copyable`, the
superclass of `Element`. Since all element classes are handle classes, a
simple assignment does not copy the element, but only creates a new
handle to an existing element. Consider the following example:

```text
h1 = NeuralField('field u', 100, 10, -5);
h2 = h1;
h1.tau = 20;
h2.tau
ans =
	20
```

Here, the handles `h1` and `h2` refer to the same underlying element.
When a parameter is changed via handle `h1`, the change will also appear
when the element is accessed via handle `h2`. In contrast, the following
code creates an actual copy of the element:

```text
h1 = NeuralField('field u', 100, 10, -5);
h2 = h1.copy();
h1.tau = 20;
h2.tau
ans =
	10
```

The two handles now point to different elements, so a parameter change
via one handle will not change the element accessed by the other handle.

### addInput

The method `addInput(inputHandle, inputComponent, optArg)` is used to
manually add an input to an element. The connections in an architecture
are in practice stored in such a way that each element has a list of
elements that it receives inputs from, and a list of the components of
these elements that serve as inputs. When creating an architecture, the
connections between the elements are typically defined via the
`addElement` function of the `Simulator` class (which calls this method
internally), such that direct calls of the `addInput` method are not
necessary in most cases.

### getParameterList

This method returns a list of the element’s parameter names as a cell
array of strings.

Note on Size Parameters
-----------------------

The framework supports DNFs and connecting elements of any
dimensionality. The activation states and outputs are realized in Matlab
as matrices with a corresponding number of dimensions. Most elements
have a parameter `size` that indicates the size of the field or other
structures represented by the element. These size parameters are vectors
with at least two elements. Following Matlab conventions, the first
entry is interpreted as the number of rows of a matrix, and parameters
referring to this first dimension are typically marked with the letter
`y`. The second entry reflects the number of columns, and corresponding
parameters are marked with the letter `x`. Parameters referring to the
third dimension (if present) are marked with the letter `z` (this leads
to the counter-intuitive sequence `y`, `x`, `z`). Higher dimensions are
not assigned a specific letter.

One-dimensional data structures are by default stored as row vectors,
and if a scalar is given as a size parameter, it is interpreted as the
number of columns in a row vector (so a value `n` given as a size
argument is interpreted as `[1, n]`). You can overwrite this default and
employ column vectors by explicitly specifying a size as `[n, 1]`, but
typically there should be no need for this.

