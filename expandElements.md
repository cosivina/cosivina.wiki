[Home](Home)  
[Expanding the Framework](expansions)  

Creating New Element Classes
============================

General Structure
-----------------

Each element class in the COSIVINA architecture is derived from the
abstract base class `Element` and has the following general form:

```matlab
% ExampleElement (COSIVINA toolbox)
%   Please provide a description of the element.

classdef ExampleElement < Element
  properties (Constant)
	parameters = struct('size', ParameterStatus.Fixed, ...);
	components = {'output', ...};
	defaultOutputComponent = 'output';
  end
  
  properties
	% parameters
	size
	...
	
	% accessible structures
	output
	...
	
	% internal variables
	...
  end
  
  methods
	function obj = ExampleElement(label, size, ...)
	  % constructor
	end
	
	function obj = init(obj)
	  % perform intialization
	end
	
	function obj = step(obj, time, deltaT)
	  % perform step
	end
	
	function obj = close(obj)
	  % close any external connections (optional)
	end
  end
end
```

Each element class must have constant properties `parameters`,
`componenent`, and `defaultOutputComponent`, which provide meta
information about this element for the `Simulator` and `StandardGUI`
classes (e.g. for checking the consistency of connections between
elements, saving/loading configuration files, or automatically creating
entries in the parameter panel). Then it must define the listed
parameters and components as actual properties, as well as any other
internal variables needed in the class. Each element should provide a
constructor, and must implement the functions `init` and `step`. A
`close` function may be implemented if required.

All other functionality (like managing the connections between elements)
is provided by the abstract superclass `Element`.

Parameters
----------

The parameters are those properties of an element that are saved in
configuration files and that can be changed by GUI controls. They should
fully specify the behavior of an element (but not its current state) in
a compact form. Each parameter must exist as a public property of the
element (it must be public to allow setting the value when loading from
a configuration file). Additionally, an entry with the parameter name
must exist in the constant `parameters` struct. Here, a status must be
specified for each parameter that describes whether the parameter may be
changed and what actions are required for the parameter change to take
effect. This is shown for a parameter `size` in the example above.

The class `ParameterStatus` defines four possible status values:

-   `Fixed`: The parameter value is fixed and cannot easily be changed
    in a running simulation. This is the case e.g. for the `size`
    parameters of most elements, which must be kept in alignment with
    the sizes of other, connected elements. Fixed parameters may still
    be changed manually.

-   `Changeable`: The parameter can be changed at any time and the
    change will take effect the next time the step function is called.
    This is the case e.g. for amplitude parameters that are multiplied
    with the input in any step, see e.g. the element `ScaleInput`.

-   `InitRequired`: The element must be re-initialized for the parameter
    change to take effect (and the element will be in the appropriate
    state for the running simulation after the initilization). This is
    the case if a parameter is not used directly in the step function,
    but is used e.g. for computing the value of an internal variable
    during initialization. It is also appropriate in constant stimulus
    elements, where the output is created only during intialization (and
    the step function is empty), see e.g. `GaussStimulus1D`.

-   `InitStepRequired`: The element must be re-initialized for the
    parameter change to take effect, but the elements components may not
    be in the appropriate state for the running simulation after this
    initialization. The step function must be called again to update the
    components. This situation arises e.g. in the `GaussKernel1D`
    element: If an interaction parameter is changed, the element must be
    re-initialized to update the interaction kernel (stored internally
    as a vector). This also resets the elements output to zero. This
    incorrect output might be used in the next simulation step before
    the element’s step function is called. To avoid this, the element’s
    step function is called manually after a parameter change.

There is an additional set of status values that specify the size
constraints for non-scalar parameters:

-   `FixedSizeMatrix`: The parameter is a matrix of fixed size.

-   `VariableRowsMatrix`: The parameter is a matrix whose number of rows
    may be changed during simulation. This is used e.g. in the class
    `TimedGaussStimulus1D`, where an *n* × 2 matrix specifies the times
    at which a stimulus is active.

-   `VariableColumnsMatrix`: The parameter is a matrix whose number of
    columns may be changed during simulation.

-   `VariableSizeMatrix`: The number of both rows and columns may be
    changed during simulations.

The parameter status is implemented as an integer value interpreted as a
string of bits, each bit yielding one piece of information. To specify
that a parameter is matrix of any type, combine one entry from the first
set with an entry from the second set using the function `bitor`, e.g.:

```matlab
bitor(ParameterStatus.Changeable, ParameterStatus.VariableRowsMatrix}
```

The parameter status values are used to take the appropriate action in
the method `setElementParameters` of the `Simulator` class. This method
is also used by the GUI controls to effect a change in a parameter
value.

Components
----------

The components are those properties of an element that can serve as
input to another element or be visualized in the GUI. Similar to the
parameters, each component must exist as a property and its name must
exist as an entry in the constant `components` property (a cell array of
strings). Additionally, one component name must be specified as
`defaultOutputComponent`, which is used when no component is specified
for a connection between two elements. This is shown for a component
`output` in the example above. Note that a property may be a parameter
and a component at the same time (e.g. the resting level `h` in the
`NeuralField` class).

Constructor
-----------

Each element should provide a constructor for easy creation of instances
of that class. For loading elements from configuration files, it is
necessary that the constructor can be called without any arguments (e.g.
by checking for `nargin > 0` and setting default values if no arguments
are provided). The first argument should be the element label (this
property is defined in the superclass `Element` and therefore exists in
every derived class), the following arguments should specify the element
parameters (though they do not need to match the actual parameters in
name or format). After the constructor has been called, all element
parameters should have valid values. The element components need not be
initialized in the constructor.

Initialization
--------------

Each element class must have an `init` function with no arguments except
for the class handle itself (called `obj` in the code above), and
returning that class handle. This function is called at the beginning of
each simulation, and may be called again after a parameter change (see
above). Its purpose is set the element components to a state in which
they may be accessed and used in the step functions of other elements.
This means in particular that it must be ensured that all component
variables are vectors/matrices of the correct size, so that other
elements can perform computations on them (like adding components of
different elements) without causing errors. The `init` function itself
should not attempt to access the components of any other elements, since
it cannot be guaranteed that those elements are already initialized.

The `init` function may also be used to perform preparatory computations
that should not be repeated in every step (like computing the
interaction kernel in the `GaussKernel1D` class). If this is done, set
the status of the involved element parameters accordingly (see above).
The function body may be empty if no initialization procedures are
required for an element.

Simulation Step
---------------

Each element class must provide a `step` function with three arguments:
the class handle, the current simulation time, and the amplitude of the
time step. For many elements, the arguments `time` and `deltaT` are not
needed and can be ignored. The step function is called once for every
element in a simulator in every time step of the simulation. The order
in which element step functions are called is determined by the order in
which elements have been added to the simulator. The step function
should update the element’s components. Its function body may be empty
if the components are static as long as parameters remain unchanged (see
e.g. `GaussStimulus1D`).

The function may access the components of other elements that this
element receives input from as
`obj.inputElements{i}.(obj.inputComponents{i})`. Here, `inputElements`
is a cell array of element handles and `inputComponents` is a cell array
of strings, containing component names. Both are properties of the
superclass `Element`, and are set appropriately if a new connection is
defined. The step function may furthermore access the property
`obj.nInputs` of the superclass to iterate over all inputs.

Close External Connections
--------------------------

If an element provides a connection to external programs, files, or
hardware, it may be desirable to close these connections upon
termination of a simulation. The `close` function of each element is
called by the `close` function of the `Simulator` class. It does not
have to be implemented if no closing or clean-up operations are
required.
