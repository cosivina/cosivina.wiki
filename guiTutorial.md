[Home](Home)  
[Tutorials and Examples](examples)  

Using the Graphical User Interface
==================================

This tutorial gives an overview on how the Graphical User Interface
(GUI) in COSIVINA works and how you can use it to test and adjust a
neurodynamic model. The descriptions are geared primarily towards the
example simulations provided with the framework (in the folder
`examples`), but all interfaces that use the `StandardGUI` class show
the same general behavior (although the controls provided in the GUI may
vary). An overview over the available simulators can be found in the
`README` file in the `examples` folder.

The example simulations are started by executing the launcher files in
the Matlab command window (e.g. `launcherOneLayerField.m`). Each
launcher file sets up an architecture and an accompanying GUI, and then
starts that GUI. This is done with the command

```matlab
gui.run();
```

at the end of each launcher file.

This initializes the GUI, iterates the steps of the associated
`Simulator` object, updates the visualizations and manages all interface
operations. When the GUI window opens, the simulation immediately and
continuously runs: Simulation steps are performed and all elements are
continuously updated. This may not be obvious if the model is in a
stable state, but it is nonetheless taking place.

The simulators all show one or more visualizations of the current state
of the neural fields in the model, and provide a number of sliders that
control certain parameters of elements in the simulation, as well as a
set of global control buttons. One-dimensional fields are typically
visualized as plots over the feature space. The default color code is
blue for field activation, red for field output (the sigmoid of the
activation), and green for inputs to a field. The input plot often
incorporates the field resting level, such that it is aligned with the
field activation in the absence of interaction effects. The output plot
is often scaled up to make it more visible. For fields over a
two-dimensional feature space, the activation distributions (and
sometimes also the field outputs) are shown as color-coded images or
surface plots.

You can now affect model parameters by using the sliders (click on
arrows for changes in small steps, click on the slider bars for larger
steps, or move the slider directly for continuous changes). The label
next to each slider indicates what parameter is controlled by it and
gives the current value of that parameter. Hovering with the mouse over
a slider or other control will generally show a more detailed
description of what that control does. In the basic example simulators
(such as `launcherOneLayerField.m`), sliders for the field and
interaction parameters are arranged in the top part of the controls
grid, sliders for the stimulus parameters in the bottom part. Here, you
can activate a stimulus by setting the stimulus strength via the sliders
on the bottom right, then change its width and position with the left
and center sliders. The field activation should then follow the stimuli.

Most simulations offer the same set of default buttons to globally
control the simulation. The Pause button simply pauses the simulation,
that is, it prevents simulation steps from being performed and
simulation time from being incremented. All controls remain usable while
the simulation is paused, and parameter changes still take effect.
However, these effects may only become visible when the simulation is
resumed. If you want to keep a simulation open in the background but are
not currently using it, it may be a good idea to pause it in order to
reduce processing load.

The Reset button resets the state of the simulation by re-initializing
all elements in the simulator. It does not reset or otherwise affect the
parameters of the elements, just their state (e.g. the activation
patterns in the neural fields are set back to the resting level, and
memory traces are set back to zero). It also sets the simulation time
back to the value *t*<sub>0</sub> specified in the `Simulator` object
(zero by default). This means that if you have time-dependent stimuli
defined for your simulation, their sequence will start over.

The Parameters button will open the parameter panel for the running
simulation in a separate window. This panel shows a drop-down menu, by
default containing a list of all elements in the simulator (although
this can be adjusted when defining the GUI). For the selected element,
the panel then lists all of its parameter values. Fixed parameters are
grayed out; for non-scalar parameters, only their type may be shown, not
the actual values. All other parameters values may be changed by setting
their value in the edit field, then pressing the Apply button at the
bottom of the panel. Parameter changes that have not been applied are
not retained when you select another element from the drop-down menu.
The parameter panel can be closed by pressing the Parameters button
again.

With the Save button, it is possible to save the complete parameter set
of the currently running simulation in a configuration file in JSON
format. Pressing the button will open a file dialog where you can choose
a file location. The simulation continues after the file has been saved.
The configuration file lists all elements in the simulator with their
connections and parameters in a human-readable format. It does not save
the current state of the simulation (like activation distributions in
fields). At a later time, you can then load from such a parameter file
using the Load button (which again opens a file dialog). When you load
from a parameter file, the whole simulation is re-initialized and its
previous state is lost. Parameter files are intended mainly to store
successful parameter sets, but you may also edit the values in the file
and then load it again. You may even change the elements and
connectivity in the JSON file, as long as it remains compatible to the
GUI. The GUI will warn you about missing elements, but still load
parameters for all matching elements (determined by class and label)
from it. When working with multiple configuration files, the function
`compareConfigFiles` (in the `auxiliary` folder) can be used to
determine what elements or parameters have been changed between them.

The Quit button ends the simulation and closes the GUI window. The last
state of the simulation is still retained in the `Simulator` object (the
variable `sim` in the example launchers). Note that this is not
guaranteed if you terminate the GUI by other means than the Quit button,
though it will typically still be the case. This means you may access
elements of that simulator, read out their components, manually change
parameters, or create a copy of the simulation (see Section
[Running a Simulation in Offline Mode](runningSimA) and example below). To continue the simulation in the
GUI, execute `gui.run()` again (if you execute the launcher script
again, a new simulator will be created and the previous state will be
lost).

The `run` function of the GUI may be called with additional arguments: A
maximum simulation time, a flag to force initialization, a flag to close
the simulator when the GUI is closed, and a simulator handle. For
instance, the call `gui.run(1000, true);` runs the simulation and quits
when simulation time reaches 1000; also, it forces an initialization of
the simulator when the GUI is started (so any previous state is lost).
The fourth argument (specifying a new simulator handle) can be used like
this:

```matlab
gui.run(); % run sim in the GUI, quit at some point
sim2 = sim.copy(); % create a copy of sim
gui.run(inf, false, false, sim2); % try something in the copy
gui.run(inf, false, false, sim); % continue where the copy was made
```

Here, the GUI is first run with the original `Simulator` object `sim`
unto some point, and then is closed with the Quit button. A copy `sim2`
of the current simulation is created. The GUI is then launched again
with this copy, continuing at the same point in the simulation where it

had just been interrupted. For example, you can try out one possible
action in the simulation after you have build up a certain activation
pattern in the fields. The GUI is closed again with the Quit button, and
then restarted with the original `Simulator` object. This object is
still in the same state as it was when the copy was made, so you can
continue from this state again and try out another course of action. In
the same fashion, you could also create more copies to try out different
things, always starting from the same state.
