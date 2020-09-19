[Home](Home)  
[Structure of the Framework](frameworkStructure)  

Simulator Class
===============

The `Simulator` class holds all elements of an architecture, manages the
connections between them, allows to run the whole architecture as a
coupled dynamic system and provides easy access to individual
components. It furthermore contains methods to save an architecture to
or load it from a configuration file. Below we describe the functions
for creating, expanding, and using a `Simulator` object.

Methods for Creating and Expanding the Simulator
------------------------------------------------

### Constructor

A new `Simulator` object can be created by calling the constructor
without any arguments, e.g. `sim = Simulator()`. Optional arguments can
be provided in the form of parameter name / value pairs (where the
parameter name is given as a character string). The parameters `’tZero’`
(the starting time of the simulator, default is 0) and `’deltaT’` (the
time step, default is 1) can be set, or an architecture can be loaded
from a configuration file in JSON format by specifying the parameter
`’file’` and the filename, or it can be loaded from a parameter
structure by giving the parameter `’struct’` and the struct.

#### Examples

`sim = Simulator();`
:   creates an empty simulator object with default settings

`sim = Simulator(’deltaT’, 0.1, ’tZero’, 500);`
:   creates an empty simulator object with a time step of 0.1 and a
    start time of 500

`sim = Simulator(’file’, ’threeLayerArchitecture.json’);`
:   creates a simulator object by loading the architecture and parameter
    settings from the specified JSON-file

`sim = Simulator(’struct’, threeLayerArchtecture);`
:   creates a simulator object by loading the architecture and
    parameters from the struct `threeLayerArchtecture`; the struct must
    be a valid parameter struct, created e.g. by loading from a
    parameter file using the JSONlab toolbox

### addElement

This method provides the key capacity of the `Simulator` class for
constructing architectures, by a adding a new element to the `Simulator`
object. The function is called in the form


```matlab
sim.addElement(elementHandle, inputLabels, inputComponents, 
  targetLabels, componentsForTargets)
```	  

The element handle is typically created by calling the constructor of
the element that is to be added and providing the necessary parameters
for the element. The four following arguments are all optional, and
describe the connectivity of the new element to the existing elements of
the architecture. They can each be either a single string or a cell
array of strings, or be an empty matrix if no connections are to be
specified.

-   `inputLabels` - the labels of those existing elements in the
    architecture from which the newly added element receives inputs

-   `inputComponents` - the components of the elements specified in
    `inputLabels` that are to be used as inputs for the new element; if
    the new element receives multiple inputs, both `inputLabels` and
    `inputComponents` should be cell arrays of strings, with each pair
    of entries from the two cells specifying one input; the whole
    argument `inputComponent` or individual elements of the cell array
    may be replaced by an empty array `[]`, in which case the default
    output component of the specified input elements is used

-   `targetLabels` - the labels of those elements in the architecture
    that are to receive input from the new element

-   `componentsForTarget` - the components of the new element that
    should serve as inputs for the elements specified in `targetLabels`;
    analogous to the `inputLabels` and `inputComponents` arguments,
    multiple targets may be specified through cell arrays of strings,
    and `componentsForTarget` may be omitted if the default output
    component of the new element is to be used

### addConnection

This method creates one or more new connections between existing elements in the \texttt{Simulator} object. Typically, this method is not needed for building architectures, since connections can be created together with new elements using the method \texttt{addElement}; but the option to create new connections separately is provided for convenience. The method call takes the form

```matlab
sim.addConnection(inputLabels, inputComponents, targetLabel)
```

with the following arguments:

-   `inputLabels` - the labels of those existing elements in the architecture that 
    are the source of the newly added connections; may be either a single string, 
    or a cell array of strings

-   `inputComponents` - the components of the elements specified in `inputLabels` 
    that are to be used as input to the element specified by `targetLabel`; 
    may be either a single string, or a cell array of strings (with the same size 
    as `inputLabels`); if an empty array is provided for one or more entries in the
    cell array, the standard output component of the specified element is used as input

-   `targetLabel` - the label of the existing element in the architecture that is the 
    target of the new connections; must be a single string

### copy

Creates a copy of the simulator object and all of its elements. Since
the class `Simulator` is a handle class, a simple assignment does not
copy the object, but only creates a new handle to the existing object
(see [sct:Element:Methods:copy] for detailed explanation). The copy
method can be used to create different branches of a simulation, which
can be run independently to directly compare how a model that is in a
certain state behaves under different conditions.

For instance, you may have an architecture with a complex working memory
representation, that takes some time to be built. You may then, after
forming this representation, create several copies of the simulator
object to test how the model behaves when different new inputs are
applied. This way, you do not need to form the working memory
representation repeatedly, and can be sure that you always start with
the exact same state when comparing different conditions.

Methods for Running the Simulator
---------------------------------

### run

The method runs the simulator (i.e. performs simulation steps) until a
specified time step is reached. It can initialize the simulator and
close it after finishing if requested. It is called as
`sim.run(tMax, initialize, close)`, where the boolean arguments
`intialize` and `close` are both optional.

If the simulator is not yet initialized or if an initialization is
explicitly requested by setting the argument `initialize` to `true`, the
`init` method is called (see below), which initializes all elements and
sets the time to `tZero`. Otherwise, the simulation continues from the
current state of the simulator. This means that a single continuous run
may be replaced by multiple successive calls of `run` (with increasing
values for `tMax`), allowing e.g. to perform analysis of the simulator’s
state or change settings between the individual runs.

If the argument `close` is supplied and its value is `true`, all
elements are closed after completion of the run by calling their `close`
method (see `close` method below).

### init

The `init` method initializes all elements in the simulator object (by
calling each element’s `init` method), and sets the simulator time
property `t` to the value `tZero`. It takes no arguments and returns the
initialized simulator object. If the simulator was already initialized,
all information about its previous state is lost.

### step

The `step` method performs a single simulation step (updating of the
dynamical system’s state according to the Euler method) by calling each
element’s `step` function, and increments the simulator’s time property
`t` by `deltaT`. It takes no arguments and returns the initialized
simulator object.

Note: The elements are processed (i.e. their `step` functions called) in
the order they were added to the simulator. The order may make a
difference for the exact behavior of the system.

### close

The `close` method terminates all external connections by calling each
element’s `close` method. Note: The `close` method is used primarily to
disconnect elements that provide interfaces to hardware. It does not
affect most other elements, and is typically not required in pure
simulation settings.

Element Access Methods
----------------------

### isElement

The method call `sim.isElement(s)` checks whether the string `s` is the
label of any element in the object `sim`, and returns a boolean value.

### getElement

The method call `sim.getElement(s)` returns a handle to the element with
label `s` if such an element exists in the simulator object, and an
empty matrix otherwise.

### getComponent

The method call `sim.getComponent(s, c)` with string arguments `s` and
`c` returns the component with name `c` of element with label `s` if
such exists. Otherwise it returns an empty matrix and throws a warning.

### setElementParameters

The method call
`setElementParameters(elementLabels, parameterNames, newValues)` allows
the user to change parameter values of one or more elements in the
simulator. The arguments `elementLabels` and `parameterNames` may be
either strings or cell arrays of strings. You may either specify a
single element and one or more parameters, or pairs of element labels
and parameter names that each specify one parameter to be changed. The
argument `newValues` must be a single value or a cell array of values,
matching the number of specified parameters. The type of each entry in
`newValues` must be appropriate for the corresponding parameter.

After setting the parameter values, the function will automatically
re-initialize the affected elements and call the `step` function if this
is necessary for the change to take effect (see
Section [Creating New Element Classes](../expansions/elements) for details). This re-initialization
may be required if a parameter value is not used in each step of an
element, but only in some preparatory computation (like computing of an
interaction kernel, which is done only once). The dynamic elements in
the framework (`NeuralField`, `MemoryTrace`, and `DynamicVariable`) do
not have any parameters that would require re-initialization, so the
state of the system is not altered by the `setElementParameters`
functions.

Certain parameters are considered fixed and cannot be changed by this
function. It is still possible to access and change these parameters
manually, but it may require special care to do this, especially during
a running simulation (for instance, changing the size of one element
will often require adjustment of other elements as well). Using the
`setElementParameters` is generally the safer and easier way to perform
parameter changes.

Methods to Assist in Debugging and Optimization
-----------------------------------------------

### tryInit and tryStep

The methods `tryInit` and `tryStep` perform the same operations as
`init` and `step`, but provide additional information if an error
occurs. In that case, the label of the element that caused the error is
displayed together with all its properties. The `tryStep` function also
displays information about the element’s inputs, since a frequent cause
of erros is mismatch between the sizes of connected elements. If no
errors occur, the methods performs a valid initialization or step of the
simulator object.

### stepWithTimer and runWithTimer

The method `stepWithTimer` performs a simulation step while measuring
the runtime of each element, and returns a vector of times with one
entry for each element (ordered in the same way as the `Simulator`
object’s `elementLabels` property). The method `runWithTimer` can be
used in the same way as `run`, but internally calls `stepWithTimer` and
returns a vector of total runtimes for each element. An easy way to
display the runtimes associated with each element is the following:

```matlab
runtimes = sim.runWithTimer(100);
[sim.elementLabels', num2cell(runtimes)]
```

