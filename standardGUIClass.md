[Home](Home)  
[Structure of the Framework](frameworkStructure)  

GUI
===

The graphical user interface of the framework makes it possible to
change parameter values while a simulation is running, so that the
behavior of an architecture can be observed and adjusted online.
Currently there is one type of GUI implemented in the `StandardGUI`
class. Each `StandardGUI` object is connected to a single `Simulator`
object. A specific GUI is built up by arranging *visualizations* and
*controls*: The visualizations are graphical elements like plots or
images that show selected components of the architecture elements.
Controls can be buttons, sliders, dropdown menus and other objects that
are connected to selected parameters of the architecture elements.
Certain controls can globally affect the simulation that is run in the
GUI (e.g. pausing or ending the simulation). As a default interface to
access and change any (non-fixed) parameters, the `StandardGUI` offers a
parameter panel, implemented in the separate class `ParameterPanel`. In
this panel, an element from the architecture can be selected via a
dropdown menu. All of its parameters are then displayed and their values
can be changed via edit fields.

The `StandardGUI` class can be used in two different ways: Either in a
full online mode, in which the GUI itself controls the running
simulation; or in a passive mode for visualization of externally
controlled simulation only. The first mode is started by the method
`run`, the second mode is used by calling the methods `init`,
`updateVisualizations`, and `checkAndUpdateControls`.

GUI Layout
----------

The `StandardGUI` has one main figure window on which controls and
visualizations can be arranged freely. To make the arrangement of items
more convenient, two spatial grids over this window can be defined: The
*visualizations grid* and the *controls grid*. When a new `StandardGUI`
object is created, the positions and sizes of these grids can be
specified. The grid position in the main window must be given in
relative coordinates (as four-element vector, as used e.g. to place
plots in Matlab). The grid size is given by a two-element vector,
determining the number of cells vertically and horizontally. An example
is shown in Figure 1. The locations of controls and
visualizations can then be given as positions in the respective grid,
and a size within the grid can be specified if they should span multiple
grid cells. Alternatively, all positions can also specified manually as
relative positions in the figure.

![Grids Example](../gridsExampleLauncherField1l.png)
Figure 1: Layout of the GUI in `launcherField1l.m` using
visualizations and controls grids. The 2 x 1 visualizations grid
(blue) and the 6 x 4 controls grid (red) are overlaid over the
actual GUI.

A position within the grid is described by a two-element vector `[v, h]`
(vertical and horizontal position), with `[1, 1]` being the top left
cell of the grid. While the typical usage is to describe positions by
integer values in this grid, non-integer real values and values that
fall outside of the specified grid are permissible.

For the visualizations grid, there is an additional parameter
`visGridPadding` that determines a space left between the actual
visualization and the border of the grid cell. It is given relative to
the size of the figure window.

Note that the grids for controls and visualizations may also overlap. An
example can be seen in the file `launcherCoupling.m`, where the controls
grid covers the whole window (but no controls are actually placed in the
area occupied by visualizations).

Parameter Panel
---------------

The parameter panel can be opened in a separate figure window via an
appropriate button in the main window. By default, the parameter panel
generates a list of all elements in the connected `Simulator` object and
shows them in a dropdown menu. For the selected elements, it shows all
of its parameters with an edit field containing the parameter values.
The values may be changed for non-fixed element parameters, with the
changes taking effect after the `Apply` button at the bottom of the
panel is clicked. (Note: Changes made for one element are lost if the
selection in the dropdown menu is changed without clicking `Apply`
first.)

The element list for the parameter panel can be customized by specifying
a list of entries and a list of the corresponding elements or element
groups in the `StandardGUI` constructor. This customization supports
three functions:

-   to list the elements in the parameter panel with more descriptive
    labels than are actually used in the architecture;

-   to eliminate elements from the parameter panel’s dropdown menu, e.g.
    to make the list more concise by removing entries that do not have
    any changeable parameters or that should not be changed by the user;

-   to group elements together, such that changes made via the parameter
    panel affect a group of elements rather than a single element.

The customization is performed via two parameters `elementGroups` and
`elementsInGroups`. The first is a cell array of strings, with each
string specifying one entry in the parameter panel’s dropdown menu (you
may use descriptive labels here, the entries do not have to match the
actual element labels). The second parameter `elementsInGroups`
specifies one or more elements (via their labels) that are to be
associated with the corresponding entry in `elementGroups`. It is either
a cell array of strings (if each menu entry is associated with only one
element) or a cell array of cell arrays of strings (you may also mix
string and cell array of string entries).

Methods
-------

### Constructor

A new `StandardGUI` object is created by calling the class constructor
in the form

```matlab
StandardGUI(simulatorHandle, figurePosition, pauseDuration, ...
	  visGridPosition, visGridSize, visGridPadding, ...
	  controlGridPosition, controlGridSize, ...
	  elementGroups, elementsInGroups, figureTitle)
```

All arguments except `figurePosition` are optional.

-   `simulatorHandle` - handle to the `Simulator` object that is to be
    run by the GUI; if the argument is 0, the GUI will be created
    without being connected to a specific simulator; it must then be
    connected later using the `connect` method or by specifying a
    simulator handle when calling `run`

-   `figurePosition` - position of the GUI’s main figure window as a
    four element vector `[posX, posY, width, height]`

-   `pauseDuration` - duration of pause for every simulation step
    (default = 0.1, should be set lower for computationally costly
    simulations)

-   `visGridPosition` - position of the visualizations grid in the GUI
    window in the format `[posX, posY, width, height]`, in normalized
    coordinates (relative to figure size)

-   `visGridSize` - grid size of the visualizations grid as a
    two-element vector `[rows, cols]`

-   `visGridPadding` - padding of the visualizations within the grid
    cells (relative to figure size), as scalar or as vector
    `[padHor, padVert]`

-   `controlGridPosition` - position and size of the controls grid in
    the main figure window in relative coordinates (four element vector)

-   `controlGridSize` - grid size of the controls grid (two-element
    vector)

-   `elementGroups` - dropdown menu entries for the parameter panel
    (cell array of strings)

-   `elementsInGroups` - labels of elements associated with dropdown
    menu entries (cell array of strings or cell array of cell array of
    strings)

-   `figureTitle` - character string that is displayed in the GUI
    window’s title bar

### addVisualization

The method call

```matlab
gui.addVisualization(visualization, positionInGrid, sizeInGrid, gridSelection)
```

adds the visualization specified in the first argument to the GUI. If
the second argument is specified (as a two-element vector `[row, col]`),
the visualization will be placed at this position in the GUI’s
visualization grid. If the third argument is specified (also a
two-element vector), the visualization will span the specified number of
grid cells vertically towards the bottom and horizontally to the right;
otherwise, it will cover one grid cell. Alternatively, the position of
the visualization can be specified directly in the visualization object,
without making use of the GUI’s visualizations grid. Finally, if you set
the optional argument `gridSelection` to `’control’`, the visualization
will be placed at the specified location in the control grid rather than
the visualizations grid.

### addControl

The method call

```matlab
gui.addControl(control, positionInGrid, sizeInGrid, gridSelection)
```

adds the control specified in the first argument to the GUI. Position
information can be specified analogously to the `addVisualization`
method. Set the last parameter to `’visualization’` to place a control
element in the visualizations grid.

### connect

The method call

```matlab
gui.connect(simulatorHandle)
```

sets the simulator object that is connected with the GUI (that is, which
is run in the GUI). The method can be used if no simulator was specified
in the constructor call for the GUI, or if the GUI should be connected
to a different simulator than originally specified. An error is thrown
if the new simulator does not contain the elements, parameters, and
components that are specified in the GUI’s controls and visualizations.

### run

The method call

```matlab
gui.run(tMax, initializeSimulation, closeSimulation, simulatorHandle)
```

runs the simulation in the GUI until it reaches simulation time `tMax`.
If not specified, `tMax` is set to infinity by default, meaning that the
simulation will run until stopped manually from the GUI. The optional
boolean argument `intializeSimulation` specifies whether the connected
`Simulator` object should be initialized upon start of the GUI. By
default, the `Simulator` object is only initialized if it was not
initialized before. If the `Simulator` object is already initialized, it
will continue at its current state. The optional boolean argument
`closeSimulation` specifies whether the `close` function of the
simulator should be called when the GUI is closed (to close connections
to external software or hardware; false by default, not needed in pure
simulation settings). The optional argument `simulatorHandle` can be
used to specify the simulator object that will be run in the GUI. This
can be used if no simulator was specified when creating the GUI object,
or when the GUI should be run with a different simulator object than
originally specified (e.g. a new copy of the original simulator).

Note: If you quit the GUI via a GUI control, or if the GUI stops after
reaching a specified simulation time `tMax`, the simulator object
remains in the state that it last had in the GUI. If you call the `run`
method again afterwards without explicitly requesting an initialization,
you can continue the simulation from this point.

### init

The method call `gui.init()` initializes the GUI and opens the GUI’s
main figure window. It should be used if the GUI is to be used in an
offline mode, with visualizations updated by explicit function calls
(see below). If you use the `run` function, the GUI is initialized
automatically.

### step

The method call `gui.step()` performs a single step in the connected
simulator object, unless the simulation is paused. It then updates all
visualizations, checks the controls for changes and applies those to the
simulator object, and updates the controls themselves where necessary.
The method also checks for changes in the flags that can be set by the
global control buttons (like pause, save, and quit), and performs the
corresponding operations (like starting a file selection dialog or
closing the GUI).

### updateVisualizations

The method call `gui.updateVisualizations()` updates all visualizations
in the GUI to reflect the current state of the connected simulator
object.

### checkAndUpdateControls

The method call `checkAndUpdateControls` checks all controls for changes
and applies these to simulator object. It also updates the state of
control elements to reflect parameter changes (e.g. slider positions).
NOTE: Control buttons (like pause, save, and quit) will set the
appropriate flags in the StandardGUI object, but have no further
effects. The effects have to be implemented manually in the code calling
this method.
