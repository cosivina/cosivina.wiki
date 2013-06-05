Using the GUI for Visualization in Offline Mode
===============================================

In some cases, you may want to have a visualization of your simulation
as it is provided by the GUI, but not actually hand over control to a
GUI. For instance, you may want to run many trials of a certain
experiment in your model. You can write a script that sets up the
architecture and then repeatedly runs it, collecting results at the end
of each trial and perhaps performing analysis on them. In such a
setting, it is still possible to use the `StandardGUI` class and the
visualization classes to show the state of the simulation, either for
every simulation step or only for selected ones. You can find the code
for this example in the file `exampleC.m`.

We will show this for an example architecture similar to the one used
before. However, here we will use time-dependent stimuli to set up a
simulation time course without the need to change parameter values while
the simulation is running. The architecture is created with the
following code:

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

We have first specified some shared parameter and timing values that are
used in multiple elements. (It is good practice to define these as
explicit variables, so they can be changed in one place.) The
architecture consists of a neural field with lateral interactions, same
as before. The Gaussian stimuli are now replaced by time-dependent
Gaussian stimuli. The constructors for these take one additional
argument, an *N* × 2 matrix of start and stop times. Here the stimuli
are only activated for one time period, so the matrix has only one row.
Also note that we have set the end time to infinite, so the stimuli will
remain active as long as the simulation is runnig.

Beside these localized inputs, we have defined a global boost input,
implemented through the element `TimedCustomStimulus`. In the
constructor call, the stimulus pattern is simply set to 2, so this value
will be added to every point in the field. We could also specify a
pattern here that is the same size as the field itself, but we just want
a homogeneous input. Furthermore, a noise input is added to the field,
so that the simulation will produce stochastic results.

For the most basic visualization, we set up a GUI with a plot of the
field and the Gaussian inputs:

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

As a new visualization element, we also add a display of the simulation
time to this GUI:

    gui.addVisualization(TimeDisplay(), [1, 3], [1, 1], 'control');

This text-based visualization is placed in the control grid of the GUI
here, by giving the string `’control’` as optional last argument.

We can now run the simulation manually, by calling the step function in
a loop, and showing the state of the simulation in the GUI for each
step. In the simplest form, the code looks like this:

    sim.init();
    gui.init();

    while sim.t < tMax
      sim.step();
      gui.updateVisualizations();
      pause(0.05);
    end

First both the simulator and the GUI are initialized. A loop is set up
with the simulation time used as termination condition (the time `sim.t`
is automatically incremented in every call of the step function). In
each iteration, a simulation step is performed and the current state of
the simulation is shown in the GUI by calling
`gui.updateVisualizations`. A pause may be introduced to make it easier
to follow the simulation.

Some interactivity can be re-introduced to the GUI, for instance to
pause or abort the simulation. We add the controls to the GUI as before:

    gui.addControl(GlobalControlButton('Pause', gui, 'pauseSimulation', ...
      true, false, false, 'pause simulation'), [2, 3]);
    gui.addControl(GlobalControlButton('Quit', gui, 'quitSimulation', ...
      true, false, false, 'quit simulation'), [3, 3]);

However, since the GUI isn’t actually in control of the simulation, the
effects of the controls have to be implemented manually in the script.
The controls defined here set properties in the `StandardGUI` object,
namely `pauseSimulation` and `quitSimulation`. These can be checked in
the script, yielding the extended loop:

    sim.init();
    gui.init();

    while sim.t < tMax
      if ~gui.pauseSimulation
        sim.step();
      end
      if gui.quitSimulation
        gui.close();
        break;
      end
      
      gui.checkAndUpdateControls();
      gui.updateVisualizations();
      pause(0.05);
    end

Here, a call of the GUI function `checkAndUpdateControls` is introduced
in every loop iteration, so that button presses can be detected. The
step function is only called when the gui is not paused (and implicitly,
the time variable is only incremented in these cases). When the Quit
button has been pressed, the gui is closed and the simulation is
terminated.

Rather than visualizing each step, it is also possible to show the state
of the simulation only at specific time steps. In the example above,
this could be done by introducing an if-clause and only calling the GUI
update at intervals or at predefined times. In the following example,
the complete simulation is run (repeatedly for multiple trials), and
only the result is shown (paused until a key is pressed). The controls
are not functional and should be omitted in this example:

    sim.init();
    gui.init();

    nTrials = 5;
    for i = 1 : nTrials
      sim.run(tMax, true);
      gui.updateVisualizations();
      pause;
    end
    gui.close();

These examples can be freely expanded. For instance, you may add an
analysis of the results (at the end of each trial or at certain time
steps), or add a termination condition that depends on the state of the
fields. Use the `getElement` or `getComponent` methods of the simulator
to access the state of the simulator elements in the script.
