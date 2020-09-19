[Home](Home)  
[Tutorials and Examples](examples)  

Using the GUI in Customized Simulations
=======================================

In some cases, you may want to have a visualization of your simulation
as it is provided by the GUI, but not actually hand over control to this
GUI. For instance, you may want to run many trials with a fixed time
course, and observe how the model behaves. Or, you may want to have
custom code for analysis or modification of the model behavior
integrated into the simulation, in a way analogous to what was described
in Section [sec:runningSimA]. This section describes how to achieve
this.

The first scenario uses the GUI only for visualization, and all control
elements are omitted. The code for this scenario can be found in the
file `exampleC`. An example architecture is set up similar to the one
used before. However, here we will use time-dependent stimuli to set up
a simulation time course without the need to change parameter values
while the simulation is running. The architecture is created with the
following code:

```matlab
% create object sim by constructor call
sim = Simulator();

% shared element parameters
fieldSize = 100;

% timing parameters
tMax = 200;
tStimOn = 25;
tBoost = 100;

% add elements
sim.addElement(NeuralField('field u', fieldSize, 10, -5, 4));
sim.addElement(...
  LateralInteractions1D('u -> u', fieldSize, 4, 15, 10, 0, -0.6), ...
  'field u', 'output', 'field u', 'output');
sim.addElement(...
  TimedGaussStimulus1D('stim A', fieldSize, 5, 4, 25, [tStimOn, inf]), ...
  [], [], 'field u');
sim.addElement(...
  TimedGaussStimulus1D('stim B', fieldSize, 5, 4, 75, [tStimOn, inf]), ...
  [], [], 'field u');
sim.addElement(TimedCustomStimulus('boost', 2, [tBoost, inf]), ...
  [], [], 'field u');
sim.addElement(NormalNoise('noise', fieldSize, 0.5), [], [], 'field u');
```

We have first specified some shared parameter and timing values that are
used in multiple elements. (It is good practice to define these as
explicit variables, so they can be changed in one place.) The
architecture consists of a neural field with lateral interactions, just
as in the previous examples. The Gaussian stimuli are now replaced by
time-dependent Gaussian stimuli. The constructors for these take one
additional argument, an *N* × 2 matrix of start and stop times. Here,
the stimuli are only activated for one time period, so the matrix has
only one row. Also note that we have set the end time to infinite, so
the stimuli will remain active as long as the simulation is runnig.

Beside these localized inputs, we have defined a global boost input,
implemented through the element `TimedCustomStimulus`. In the
constructor call, the stimulus pattern is simply set to 2, so this value
will be added to every point in the field. We could also specify a
pattern here that is the same size as the field itself, but we just want
a homogeneous input. Furthermore, a noise input is added to the field,
so that the simulation will produce stochastic results.

For the most basic visualization, we set up a GUI with a plot of the
field and the Gaussian inputs:

```matlab
% create the gui object
gui = StandardGUI(sim, [50, 50, 700, 500], 0.05, ...
  [0.0, 1/4, 1.0, 3/4], [1, 1], 0.1, ...
  [0.0, 0.0, 1.0, 1/4], [3, 3]);

% add a plot of field u (with activation, output, and inputs)
gui.addVisualization(...
  MultiPlot({'field u', 'field u', 'stim A', 'stim B'}, ...
  {'activation', 'output', 'output', 'output'}, [1, 10, 1, 1], ...
  'horizontal', {'YLim', [-12.5, 12.5], 'Box', 'on'}, ...
  {{'b', 'LineWidth', 2}, {'r'}, {'g'}, {'g'}}, ...
  'field u', 'field position', 'activation/ouput/input'), ...
  [1, 1]);
```

As a new visualization element, we also add a display of the simulation
time to this GUI:

```matlab
gui.addVisualization(TimeDisplay(), [1, 3], [1, 1], 'control');
```

This text-based visualization is placed in the control grid of the GUI
here, by giving the string `’control’` as optional last argument.

We can now run the simulation manually, by calling the step function in
a loop, and showing the state of the simulation in the GUI for each
step. In the simplest form, the code looks like this:

```matlab
sim.init();
gui.init();

while sim.t < tMax
  sim.step();
  gui.updateVisualizations();
  pause(0.05);
end
```

First both the simulator and the GUI are initialized. A loop is set up
with the simulation time used as termination condition (the time `sim.t`
is automatically incremented by `deltaT` in every call of the step
function). In each iteration, a simulation step is performed and the
current state of the simulation is shown in the GUI by calling
`gui.updateVisualizations`. A pause may be introduced to make it easier
to follow the simulation. The GUI may optionally be closed at the end of
the simulation by adding the function call `gui.close();` after the
while-loop.

We can also add additional custom code into this loop to change the
behavior of the simulation or to analyze the results. For instance, we
may stop the simulation as soon as a sufficiently strong activation peak
has formed in the field, and then determine the locations of all peaks
in the field. The extended while-loop then looks like this:

```matlab
while sim.t < tMax
  sim.step();
  gui.updateVisualizations();
  pause(0.05);
  
  act = sim.getComponent('field u', 'activation');
  if any(act > 5)
    [nPeaks, peakPos] = singleLinkageClustering(act > 0, 3, 'circular');
    break;
  end
end
```

Here, the method `sim.getComponent` is used to read out the field
activation in every simulation step. If the activation at any point
exceeds a threshold, the locations of all activation peaks in the field
are determined using the function `singleLinkageClustering` (an
auxiliary function included in COSIVINA). The while-loop is then
interrupted. If no peak forms, the while-loop still ends at time `tMax`.

Rather than visualizing each step, it is also possible to show the state
of the simulation only at specific time steps. In the example above,
this could be done by introducing an if-clause and only calling the GUI
update at intervals or at predefined times. In the following example,
the complete simulation is run (repeatedly for multiple trials), and
only the result is shown (paused until a key is pressed). To this end,
we create a loop over trials, and replace the call of `sim.step()` with
a call to `sim.run(tMax, true)`, which initializes the simulation and
runs it until the specified time is reached.

```matlab
sim.init();
gui.init();

nTrials = 5;
for i = 1 : nTrials
  sim.run(tMax, true);
  gui.updateVisualizations();
  pause;
end
gui.close();
```

The second scenario described in this section uses the full GUI with all
of its control elements, but inserts some custom code into each
simulation step. The code for this scenario is given in the file
`exampleD`. The example uses the same simple architecture and the same
GUI as introduced in `exampleB`.

Inserting custom code in the simulation is not possible when using the
method `gui.run`. So instead, we use a while-loop over time steps again,
and call the method `gui.step` within this loop. In the simplest form,
the code to run the GUI in this fashion looks like this:

```matlab
sim.init();
gui.init();

while ~gui.quitSimulation && sim.t < tMax
  gui.step();
end
```

Again, we first have to initialize the simulation and the GUI. The
while-loop is terminated either when a specified time `tMax` is reached
in the simulation, or if the GUI is closed. The latter is determined via
the boolean property `quitSimulation` of the GUI object, which is set to
true if either the `Quit` button is pressed, or if the GUI figure window
is closed. Note that the GUI object is still present in the workspace
and still valid after the figure window has been closed.

The `step` method of the GUI object covers all operations that are also
performed in each time step when using the `gui.run` method. It calls
the step function of the connected simulator object (to update field
activations etc.), updates all visualizations, checks for any changes in
the control elements and applies these changes, and finally updates the
control elements themselves if necessary. It also introduces a brief
pause for viewing the simulation (as specified by the GUI object’s
`pauseDuration` property), and it deals with presses of the control
buttons (e.g. for pause, save and quit).

Note that such control button presses can influence the number of
iterations in the while-loop. While the `Pause` button is pressed, the
simulator object is not updated and the time variable `sim.t` is not
incremented. (If you want to check within the code whether the
simulation is paused, access the boolean property `pauseSimulation` of
the GUI object.) And when the `Reset` button is pressed, the timer is
set back to its initial value.

We can now add custom code into the while loop that accesses and changes
the status of the simulator object (or of the GUI). For instance, we may
want to turn off the input as soon as an activation peak of sufficient
strength has formed in the field. The extended while-loop for this
behavior looks like this:

```matlab
while ~gui.quitSimulation && sim.t < tMax
  gui.step();
  
  if any(sim.getComponent('field u', 'activation') > 5)
    sim.setElementParameters('stim A', 'amplitude', 0);
    sim.setElementParameters('stim B', 'amplitude', 0);
    gui.checkAndUpdateControls();
  end
end
```

We access the field activation in the same way as in the previous
example. Then we change the amplitudes of the stimuli to zero using the
`setElementParameters` method (internally, this will cause a
re-initialization of the two stimulus elements to apply this change).
Finally, we call the method `gui.checkAndUpdateControls`. This is
necessary here to make sure that the sliders in the GUI correctly
reflect the externally induced change in stimulus amplitudes.

In this fashion, it is possible to execute any custom code to access and
change the state of the simulation, or to analyze its behavior. Keep in
mind that while this approach may be the easiest way to generate a
certain effect in the simulation, it is not necessarily the most elegant
one. If the desired effect should form a part of the modeled behavior,
then it should ideally be integrated into the neurodynamic architecture,
rather than being performed algorithmically outside of the system. And
if the effect cannot be achieved with the existing elements in the
COSIVINA framework, you may consider creating a new element, as
described in the chapter [Expanding the Framework](../expansions).
