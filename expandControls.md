[Home](Home)  
[Expanding the Framework](expansions)  

Creating New Control Classes
============================

Controls are parts of a GUI that can be used to change element
parameters or other simulation variables. A typical control class will
create a graphical element such as a button or slider in the main figure
window of a GUI, and affect the parameters of one or more elements in
the connected simulator. However, none of these things are strictly
required, and a control may behave differently (like creating a new
figure window or affecting the GUI object itself). The descriptions here
are therefore held rather general. You may want to look at existing
control classes as guideline to create your own classes.

All controls are derived from the abstract base class `Control` and have
the following general form:

```matlab
% ExampleControl (COSIVINA toolbox)
%   Please provide a description of the control.

classdef ExampleControl < Control
  properties
	% class properties
  end
  
  methods
	function obj = ExampleControl(..., position)
	  % constructor
	end
	
	function obj = connect(obj, simulatorHandle)
	  % connect to simulator object
	end
	
	function obj = init(obj, figureHandle)
	  % initialize control object
	end
	
	function changed = check(obj)
	  % check control object and update simulator object if required
	end
	
	function obj = update(obj)
	  % update control object
	end
  end
end
```

Each control class must implement the `connect`, `init`, `check`, and
`update` methods.

Constructor
-----------

Each control class should have a constructor to provide an easy way for
adding that control to a GUI. The existing control classes all have an
optional last argument `position` to set the property of the same name
defined in the superclass `Control`. This argument allows the user to
explicitly specify a relative position of the control in the figure
window. Alternatively, the property is set by the `addControl` method of
the `StandardGUI` class to position the control in the controls grid.
You may ignore that property if not applicable for the type of control
you have in mind.

Connecting the Control to a Simulator
-------------------------------------

The function `connect` is used to establish a connection between a
control and the simulator object, or the specific elements that are
accessed by the control. This is done in a separate function such that
an existing GUI may be used with a different simulator object than
initially specified. This function should check that the elements and
parameters that have been specified for the control do actually exist in
the simulator, and a way to access them should be retained in the
class’s internal properties (e.g. as a handle to an element). If a
control does not actually access the simulator object or an element in
it, the body of this function may remain empty. You may also want to
define a property that keeps track of whether the control is currently
connected to a simulator or not.

Initialization
--------------

In the function `init`, the graphical elements for the control object
should be created (typically in the GUI main figure window, a handle to
which is provided as argument when this function is called by the GUI
class). The control should be rendered ready to use after the init
function has been called.

Check Control
-------------

The function `check` is called for each control in each GUI step. In
this function, it should be determined whether the control has been used
(e.g. button pressed / slider position altered). If this is the case,
the appropriate change should be applied to the element parameters or
other values that are connected to the control object. In most cases,
this can be done most efficiently by calling the method
`setElementParameters` of the `Simulator` object. The `check` function
should return a boolean value that specifies whether the control has
been used. This signals to the GUI that element parameters may have been
altered, and that it may be necessary to update the other controls (and
possibly the parameter panel) to reflect these changes.

Update Control
--------------

The function `update` is used to update the state of a graphical control
element when a change of the controlled parameter value may have
occurred due to the use of another control. For instance, the position
of a parameter slider is updated to reflect the current parameter value
after that has changed due to an action in another control or in the
parameter panel. If your control should not reflect any changes in the
controlled parameters, the body of this function may remain empty.
