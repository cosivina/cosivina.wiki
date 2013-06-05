Building a Simple DNF Architecture
==================================

In this section we illustrate how a basic DNF architecture can be built
in a Matlab script. We will then show how to use that architecture in
following sections. You find the complete code for this example in the
COSIVINA folder under `examples/exampleA.m`.

(Note: It is in principle also possible to create a full architecture by
directly editing a parameter file in JSON format, and then loading the
settings from that file. If you intend to do the latter, we suggest that
you study the parameter file of an existing architecture. The JSON
format is readable and the storage of the elements in the file largely
self-explanatory, but strict adherence to this format is required to be
able to load it from Matlab.)

As a first step, we create an empty `Simulator` object by calling the
class constructor. The default settings will be adequate in most cases,
so the object (called `sim` throughout the example) can be created by
calling

    sim = Simulator();

When we show the properties of the object (by typing its name in the
Matlab command line), we will see something like this:

    sim = 
      Simulator handle
      Properties:
            nElements: 0
             elements: {}
        elementLabels: {}
          initialized: 0
               deltaT: 1
                tZero: 0
                    t: 0

The object does not contain any elements is not initialized.

We can now successively add elements to the `Simulator` object. We will
begin with a one-dimensional neural field as first element:

```matlab
sim.addElement(NeuralField('field u', 100, 10, -5, 4));
```

The `addElement` method of the `Simulator` class is used to add the new
element to the empty architecture. The call of the constructor
`NeuralField` returns a handle to a newly created element with the given
parameters. When you want to add an element and are unsure about the
required parameters and their order in the constructor call, you can use
the command window help for all elements (as well as controls and
visualizations), for instance:

    >> help NeuralField
      NeuralField (COSIVINA toolbox)
        Creates a dynamic neural field (or set of discrete dynamic nodes) of
        arbitrary dimensionality with sigmoid (logistic) output function. The
        field activation is updated according to the Amari equation.
      
      Constructor call:
      NeuralField(label, size, tau, h, beta)
        label - element label
        size - field size
        tau - time constant (default = 10)
        h - resting level (default = -5)
        beta - steepness of sigmoid output function (default = 4)

In our example, we give this element the label `field u`, by which it
can later be referenced to set up connections or create visualizations
of its components. The next argument to the `NeuralField` constructor
specifies its size. The scalar argument `100` is interpreted as
specifying a one-dimensional field (which is always stored as a row
vector). We could also have given the argument as `[1, 100]` to obtain
the same result. The other arguments of the constructor specify further
parameters of the field (see the specifications of the this element
class above). Some or all of these may be omitted if they match the
default values (as they do here) and the actual values are to be set
e.g. via the GUI.

Note that we can also perform the above operations in two separate
steps:

```matlab
hFieldU = NeuralField('field u', 100, 10, -5, 4);
sim.addElement(hFieldU);
```

Here, we first called the constructor method and obtained an explicit
handle `hFieldU`, and then added the element to the simulator via this
handle. The handle can then later be used to access the element’s
properties (but a handle can also be obtained at any time from the
`Simulator` object through the `getElement` method). We will in the
following examples generally use the more compact form of the function
call shown above.

The neural field we have added does not have any lateral interactions,
we have to add these as a separate element. Different classes can be
used to generate lateral interactions for a one-dimensional field, such
as `GaussKernel1D` or `MexicanHatKernel1D` (a difference of two Gaussian
kernels). We will use the class `LateralInteractions1D` here, which
creates a Mexican-hat kernel with an additional global component:

```matlab
sim.addElement( ...
  LateralInteractions1D('u -> u', 100, 4, 15, 10, 15, 0), ...
  'field u', 'output', 'field u', 'output');
```

Again, we have created the element itself by calling its constructor. We
give the new element the descriptive label `u -> u`. Since this element
is to be connected to `field u`, their sizes must match (several element
types exist to couple elements of different sizes or dimensionality if
necessary). This is specified in the second argument to the constructor.
The following arguments determine the interaction strengths and widths.
The element handle returned from the constructor is the first argument
to the function `addElement`. Here, additional arguments are added to
set up the connectivity of the new element. These arguments specify, in
the order they are given: The new element should receive input from
`field u` (2nd argument), namely the component `output` of this element
(3rd); and it should itself project back to the element `field u` (4th),
which receives the component `output` of the new element as input (5th).

Note that the arguments specifying the connectivity are all character
strings. Existing elements in the architecture can be addressed via
their label (this is why a unique label must be given to every element
in an architecture). Components are addressed via their name (as a
character string). This matches the name of the property in the element
object (for instance, every element of class `NeuralField` has a
property `output`).

Since `output` is the name of the default output component of both the
`NeuralField` and the `LateralInteractions1D` classes (as well as many
others), we can simplify the above call to one of these forms:

```matlab
sim.addElement( ...
  LateralInteractions1D('u -> u', 100, 4, 15, 10, 15, 0), ...
  'field u', [], 'field u', []);
% or
sim.addElement( ...
  LateralInteractions1D('u -> u', 100, 4, 15, 10, 15, 0), ...
  'field u', [], 'field u');
```

We now add two Gaussian stimuli to the architecture:

```matlab
sim.addElement(GaussStimulus1D('stim A', 100, 5, 6, 25), ...
  [], [], 'field u');
sim.addElement(GaussStimulus1D('stim B', 100, 5, 8, 75), ...
  [], [], 'field u');
```

Stimuli do not receive any inputs, therefore the second and third
arguments remain empty. Both stimuli should project to the existing
element `field u` in the architecture, so that is the fourth argument.
One could make it explicit that `field u` should receive the component
`output` of the two stimuli as input, but since this is the default
anyway, we omit the optional 5th argument. Note that we have to create
two separate objects of the GaussStimulus1D class to add them to the
simulator object. It would not be possible, for instance, to create one
object of the GaussStimulus1D class and obtain the handle for it outside
of the `addElement` function call, and then call the `addElement`
function twice with this same object handle.

These are all elements we will use in the first architecture. When we
show the properties of the object `sim` again, we will see the
following:

    sim = 
      Simulator handle
      Properties:
            nElements: 4
             elements: {[1x1 NeuralField]  [1x1 LateralInteractions1D]  
                        [1x1 GaussStimulus1D]  [1x1 GaussStimulus1D]}
        elementLabels: {'field u'  'u -> u'  'stim A'  'stim B'}
          initialized: 0
               deltaT: 1
                tZero: 0
                    t: 0

Four elements now exist, but the object is still not initialized. We can
now either create a GUI for this simulator (see Section
(Creating a Graphical User Interface)[buildingGUIA]), or operate it in an offline mode without handing
over control to a GUI (Section [Running a Simulation in the Offline Mode](runningSimA) and [Using the GUI for Visualization in Offline Mode](offlineGUI)).
