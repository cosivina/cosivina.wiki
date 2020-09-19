[Home](Home)  
[Tutorials and Examples](examples)  

Creating a Graphical User Interface
===================================

The GUIs in the COSIVINA framework are created for a specific
architecture, and linked to a specific `Simulator` object. We will in
this example create a simple GUI for the small architecture described in
the previous sections. To do so, we first create a `StandardGUI`
element, with general GUI settings specified in the constructor. Then we
add a visualization of the field activation and several control elements
to the GUI. You can find the complete code in the file `exampleB.m`.

Creating the GUI Object
-----------------------

The `StandardGUI` object is created via a constructor call, with
arguments specifying global parameters of the GUI. We assume that a
`Simulator` object with elements as described in Example A exists in the
workspace.

```matlab
gui = StandardGUI(sim, [50, 50, 700, 500], 0.05, ...
  [0.0, 1/3, 1.0, 2/3], [1, 1], 0.1, ...
  [0.0, 0.0, 1.0, 1/3], [5, 3]);
```

The first argument `sim` is a handle to the `Simulator` object that is
connected to this GUI. The second argument specifies the figure size and
position for the GUI main window on start up (it can be freely resized
while it is running). The third argument specifies the duration of the
pause that is introduced after every simulation step. The value used
here is reasonable for relatively small architectures, where the pause
makes it simpler to follow the evolution of the field activation. For
larger architectures and field sizes, this value should be set to zero,
since the computation time slows down the simulation sufficiently for
viewing it (or even more than that).

The arguments in the next line specify the set-up of the visualization
grid of the GUI (see also Figure 1 in Section [GUI](../frameworkStructure/standardGUIClass)): We want it to occupy the
upper two-thirds of the window, and contain only a single grid cell (for
a single visualization). The last argument in this line specifies a
padding around the visualization. The arguments in the last line
analogously specify the settings for the controls grid: In this example,
the grid should cover the bottom third of the GUI main window, with
5 × 3 cells for individual control elements. No padding is provided for
the control elements. There are two more optional arguments for the
constructor call which allow customization of the parameter panel, but
we do not use them in this example.

GUI parameters may be changed after the constructor call. For instance,
if we find the pause duration to be inadequate, we can change the
behavior of an existing GUI in the following form:

```matlab
gui.pauseDuration = 0.025;
```

Note that changes to the visualization or control grid settings do not
affect graphical elements that have already been added.

Adding Visualizations
---------------------

The visualizations display one or more element components and are
typically updated after each simulation step. In this example, we
include only a single visualization, a plot of the field activation,
output, and stimuli, using the `MultiPlot` visualization class. Creating
a customized visualization requires the specification of many
parameters, so the constructor calls can become a bit cluttered. Use the
Matlab help for the visualizations, e.g.

```text
>> help MultiPlot
```

to see instructions for defining each visualizations and examples of its
use.

We add the visualization with the following command:

```matlab
gui.addVisualization(MultiPlot(...
  {'field u', 'field u', 'stim A', 'stim B'}, ...
  {'activation', 'output', 'output', 'output'}, ...
  [1, 10, 1, 1], 'horizontal', ...
  {'YLim', [-10, 10], 'Box', 'on'}, ...
  {{'b', 'LineWidth', 2}, {'r'}, {'g'}, {'g'}}, ...
  'field u', 'field position', 'activation/ouput/input'), ...
  [1, 1]);
```

The outer method call `gui.addVisualization(...)` is the generic
function for adding a visualization element to the GUI, with a
constructor call for the `MultiPlot` object yielding the first argument.
This constructor call takes several arguments to fully specify the plots
and the axes setup. The first two arguments are cell arrays of strings
that together specify *what* is plotted: Each pair of entries from these
cells specifies the source for one plot, with the first cell array
containing the element labels, the second the component names. Here, we
want to plot: The activation of `field u`, the output of `field u`, and
the outputs of both `stim A` and `stim B`. The third argument of the
constructor specifies the scales for these plots. We scale up the field
output tenfold to make changes in this component more visible (since it
only ranges from zero to one). The next argument specifies that the plot
should be oriented horizontally.

Next, we can specify settings for the axes. These are the same axes
properties that can also be provided in the `axes` call in Matlab, given
as a list of property/value pairs in a cell array. In this case, we set
the limits of the y-axis to the range `[-10, 10]`, and specify that the
axes should be enclosed by a box. In a similar way, we can set the
properties for each plot in the following argument. Here, we use a cell
array of cell arrays, with one inner cell array for each individual
plot. Within each inner cell array, we can specify line type and color
with a single string (as documented in the Matlab `plot` function),
and/or list property/value pairs for the plot. In this example, we want
the line for the field activation (the first plot) to be blue and a bit
thicker, the other plots to be in red and green, respectively. Finally,
in the last three arguments to the constructor call, we specify axes
labels and a title for the visualization.

There is then one more argument to the outer function: The vector
`[1, 1]` specifies the position of this visualization within the grid.
We could also provide another argument here specifying a size of the
visualization in the grid. For instance, the GUI in the file
`launcherCoupling.m` uses a 4 × 4 visualizations grid, in which two
plots of one-dimensional fields are placed (one horizontal, one
vertical), as well as an image for a two-dimensional field. The
arrangement of these visualizations, shown in Figure 1, is
created as follow:

```matlab
gui.addVisualization(MultiPlot(...), [4, 2], [1, 3]);
gui.addVisualization(MultiPlot(...), [1, 1], [3, 1]);
gui.addVisualization(ScaledImage(...), [1, 2], [3, 3]);
```

If one does not want to use the visualizations grid, it is always
possible to add an explicit position argument directly to the
constructor call of the visualization element instead. The position
arguments in the call of the `addVisualization` method should then be
omitted.

![Plots in visualizations grid](visGridExample4x4.png "Plots in visualizations grid")
Figure 1: Arrangement plots (for coupled one-dimensional and
two-dimensional fields) in a 4 × 4 visualizations
grid.

Since the `MultiPlot` constructor call can become so cluttered if a
large number of plots is created, an alternative method is provided to
add plots successively. The call above can be replaced by the following
operations:

```matlab
hMP = MultiPlot([], [], [], 'horizontal', ...
  {'YLim', [-10, 10], 'Box', 'on'}, {}, ...
  'field u', 'field position', 'activation/ouput/input');
hMP.addPlot('field u', 'activation', 1, {'b', 'LineWidth', 2});
hMP.addPlot('field u', 'output', 1, {'r'});
hMP.addPlot('stim A', 'output', 1, {'g'});
hMP.addPlot('stim B', 'output', 1, {'g'});
gui.addVisualization(hMP, [1, 1]);
```

Here, the arguments in the constructor call specifying the individual
plots and their sources remain empty, and the plots are then added
individually. Note that the visualization element may only be added to a
GUI once it is complete.

Adding Controls to Change Element Parameters
--------------------------------------------

For tuning the model, it is often convenient to change parameters while
the simulation is running and directly observe the effects. One way to
do that is via the parameter panel, which allows access to the
parameters of all elements. For settings that are likely to be changed
frequently during the online simulation, an even more direct way to
access them is desirable. To this end, graphical control elements can be
added to the GUI. These controls can be arranged in a control grid
analogously to the visualizations grid.

We can add a slider to control the resting level of the neural field in
the example architectures using the `addControl` method of the
`StandardGUI` class and the controls class `ParameterSlider`:

```matlab
gui.addControl(ParameterSlider('h', 'field u', 'h', [-10, 0],...
  '%0.1f', 1, 'resting level of field u'), ...
  [1, 1]);
```

The constructor of the `ParameterSlider` class takes as first argument a
descriptive label that is displayed next to the slider. The label can be
chosen freely, and does not need to match any class or parameter name
(it should however be relatively short). The second argument is the
label of the element accessed by this slider, and the third one the name
of the controlled parameter in the element. Here, we want to control the
parameter `h` (the resting level) of the element labeled `field u`. The
element label must exist in the `Simulator` object linked to the GUI,
and the element class must have a parameter of the specified name. The
following arguments specify slider range, number format for the display
of the parameter value, scaling factor and tool tip (see Controls
Reference for details).

We can add sliders for the lateral interaction strengths in the same
way. These controls are all connected to different parameters of the
element `u -> u`:

```matlab
gui.addControl(ParameterSlider('c_exc', 'u -> u', 'amplitudeExc', ...
  [0, 40], '%0.1f', 1, 'strength of lateral excitation'), [2, 1]);
gui.addControl(ParameterSlider('c_inh', 'u -> u', 'amplitudeInh', ...
  [0, 40], '%0.1f', 1, 'strength of lateral inhibition'), [2, 2]);
gui.addControl(ParameterSlider('c_gi', 'u -> u', 'amplitudeGlobal', ...
  [0, 1], '%0.1f', -1, 'strength of global inhibition'), [3, 1]);
```
  
The sliders are placed in consecutive locations in the grid via the
second argument of the `addControl` method. Note that in the last line,
we created a global inhibition slider (labeled `c_gi`) with a scaling
factor of -1. This means that when we move that slider to the right (to
more positive values), the controlled parameter `amplitudeGlobal`
becomes more negative.

We furthermore add controls for the stimulus settings, with each one
slider controlling stimulus position and one controlling stimulus
strength for each of the elements `stim A` and `stim B`:

```matlab
gui.addControl(ParameterSlider('p_s1', 'stim A', 'position', ...
  [0, 100], '%0.1f', 1, 'position of stimulus 1'), [4, 1]);
gui.addControl(ParameterSlider('c_s1', 'stim A', 'amplitude', ...
  [0, 20], '%0.1f', 1, 'stength of stimulus 1'), [4, 2]);
  
gui.addControl(ParameterSlider('p_s2', 'stim B', 'position', ...
  [0, 100], '%0.1f', 1, 'position of stimulus 2'), [5, 1]);
gui.addControl(ParameterSlider('c_s2', 'stim B', 'amplitude', ...
  [0, 20], '%0.1f', 1, 'stength of stimulus 2'), [5, 2]);
```

For the position sliders, we adjusted the slider range to the size of
field u, such that the stimuli can be centered at any position in the
field.

A single slider may also control multiple parameters. For instance, we
can set up a slider to adjust both stimulus strengths simultaneously
with the following command:

```matlab
gui.addControl(ParameterSlider('c_s', {'stim A', 'stim B'}, ...
  {'amplitude', 'amplitude'}, [0, 20], '%0.1f', 1, ...
  'stength of both stimuli'), [6, 1]);
```

The controlled elements and parameters are here given as cell arrays of
strings, with each pair of corresponding strings from the two cell
arrays fully specifying one parameter controlled by the slider. We may
also want to simply turn stimuli on and off (with a specific strength
for the on state). In this case, we can use the `ParameterSwitchButton`.
Here, we have to specify the desired values for the controlled
parameters for the pressed on non-pressed state of the button:

```matlab
gui.addControl(ParameterSwitchButton('stimuli on', ...
  {'stim A', 'stim B'}, {'amplitude', 'amplitude'}, ...
  [0, 0], [6, 6]), [6, 2]);
```

If the last two control elements are implemented in addition to the
individual sliders for the stimulus strength, there is a possibility of
conflicts between the controls: For instance, if the stimulus strengths
are set to different values by the individual sliders, the slider
position of the combined slider cannot reflect this. In the framework,
this will not lead to errors in the simulation, but there can be
inconsistencies between displayed values on the controls and the actual
parameter values. The behavior of the GUI is as follows: The last
control element that is activated (button clicked, slider moved, etc.)
sets all associated parameters to values specified by this control.
Other control elements may be updated to reflect that change if possible
(true e.g. for sliders), or they remain unchanged (true e.g. for
buttons). Similar situations can also occur if parameters are changed in
the parameter panel.

Adding Global Controls
----------------------

Special control elements to globally control the simulation can be added
in the same way as the controls to change element parameters. The
`StandardGUI` supports the following control mechanism:

-   pause the simulation

-   reset the simulation (by re-initializing all elements and resetting
    the simulation time)

-   open and close the parameter panel

-   save parameters to file

-   load parameters from file

-   quit the simulation

These functions can be performed by setting control flags in the
`StandardGUI` object via a `GlobalControlButton`. The controls for these
standard functions can be created in the GUI as follows:

```matlab
gui.addControl(GlobalControlButton('Pause', gui, ...
  'pauseSimulation', true, false, false, 'pause simulation'), ...
  [1, 3]);
gui.addControl(GlobalControlButton('Reset', gui, ...
  'resetSimulation', true, false, true, 'reset simulation'), ...
  [2, 3]);
gui.addControl(GlobalControlButton('Parameters', gui, ...
  'paramPanelRequest', true, false, false, 'open parameter panel'), ...
 [3, 3]);
gui.addControl(GlobalControlButton('Save', gui, ...
  'saveParameters', true, false, true, 'save parameter settings'), ...
  [4, 3]);
gui.addControl(GlobalControlButton('Load', gui, ...
  'loadParameters', true, false, true, 'load parameter settings'), ...
  [5, 3]);
gui.addControl(GlobalControlButton('Quit', gui, ...
  'quitSimulation', true, false, false, 'quit simulation'), ...
  [6, 3]);
```

The constructor calls for these buttons are generally independent of the
type of the GUI and the simulation, and can just be copied and
rearranged in the desired fashion for all GUIs.

An additional form of global control element is implemented in the
`PresetSelector` class. This control creates a drop-down menu from which
one of several prepared parameter settings can be selected. It invokes
the same operation as the `Load` button used above, but instead of
opening a file selection dialog uses one of a set of predefined files.
An example for its use can be seen in the file `launcherField1l_preset`.

You can now run the simulation in this GUI by calling `gui.run()`. See
Section [Using the Graphical User Interface](guiTutorial) on GUI usage and additional options in
starting the GUI. Alternatively, it is also possible to use a GUI with additional custom code, or to use it only for visualization. This is described in the following section.
