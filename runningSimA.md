[Home](Home)  
[Tutorials and Examples](examples)  

Running a Simulation in Offline Mode
========================================

We will continue here to work with the architecture set up in the
previous section, the full code for this tutorial is also contained in
the file `exampleA.m`. The simplest way to run the simulation without a
GUI is to call the `run` method of the `Simulator` class. We will
describe this below, but first, we will show how to perform the required
operations individually. First, the simulator object has to be
initialized. If we have set up a new architecture, it may be helpful to
use the `tryInit` method, which will give us detailed information if
anything goes wrong during initialization:

```matlab
sim.tryInit();
```

This should run through without any problems in our example, and the
simulator object is now initialized. We can continue to check our
architecture by performing a single simulation step with the `tryStep()`
function:

```matlab
sim.tryStep();
```

If there are any problems in the architecture – such as size mismatches
between connected elements – this function will throw an error and
inform us about which element caused the problem. It also performs an
actual step of the simulation. It is mostly sufficient to perform just
one of these trial steps, since most errors should appear immediately
when running the simulation. Again, there should be no problems in the
example we give here.

If we have used the architecture before (or are confident that
everything is correct), we can omit the previous steps and proceed
directly to the actual simulation. Still, we have to initialize the simulator
first:

```matlab
sim.init();
```

All elements are now initialized, and all the components have been
created as matrices of the correct size. Some of these are still filled
with zeros (e.g. in the connective elements), some already have
meaningful content (true for the dynamic elements and stimuli). For
instance, we can plot one of the Gaussian stimuli in the architecture:

```matlab
plot(sim.getComponent('stim A', 'output'));
```

We used the `getComponent` method here to directly access the component
`output` of the element labeled `stim A`, and should obtain the plot of
a Gaussian curve. In the same way, we can show the activation of the
neural field:

```matlab
plot(sim.getComponent('field u', 'activation'));
```

Currently, the newly initialized field is at its resting level
everywhere. It will change under the influence of the stimuli when we
run the simulation.

We can go through simulation steps manually using the `step` function,
for instance in this form:

```matlab
for i = 1 : 10
  sim.step();
end
```

If we plot the neural field activation again in the same way as before,
we will see how its activation has increased locally around the centers
of the two stimuli. The steps also counted up the internal timer of the
simulator object:

```text
>> sim.t
ans =
	10
```

If we perform another 10 steps and repeat the plot of the field
activation, we can see that supra-threshold activation peaks have formed
and observe the effect of the lateral interactions in the form of
depressed activation around the peaks. For formal analysis, we can also
store these activation patterns at different times during the
simulation.

In addition to plotting or storing the state of the system during the
simulation, we can also change the properties of elements. For instance,
we can now turn off one of the stimuli by setting its `amplitude`
parameter to zero. The easiest (and recommended) way of doing this is to
use the `setElementParameters` function of the `Simulator` class:

```matlab
sim.setElementParameters('stim B', 'amplitude', 0);
```

We can plot the output of the stimulus again to confirm that it is now
flat, and can then continue to run the simulation with further calls of
the step function.

It is also possible to access elements and their parameters more
directly. For instance, we can achieve the same parameter change with
the following code:

```matlab
hStimB = sim.getElement('stim B');
hStimB.amplitude = 0;
hStimB.init();
```

Here, we first obtain a handle of the element we want to change, then
access the parameter (a property of the element object). After changing
the parameter, the element has to be re-initialized for the change to
take effect (the stimulus pattern in the `GaussStimulus1D` element is
only created during initialization). The `setElementParameters` function
takes care of this initialization (and sometimes an additional call of
the `step` function) for us whenever necessary. You have to use the
manual access however if you want to change certain parameters that are
classified as Fixed.

Finally, for this scenario it is also possible to directly use a
time-dependent stimulus, which is provided by the element
`TimeGaussianStimulus1D`. This stimulus can be set up beforehand to be
turned off at a certain time, and would not require any parameter
changes during the simulation. An example for this is described in
Section [Using the GUI in Customized Simulations](offlineGUI).

We can simplify the code for performing the simulation by utilizing the
`run` method of the `Simulator` class. The operations described above
(from the initialization on) can then be replaced with the following
piece of code:

```matlab
sim.run(10, true);
sim.setElementParameters('stim B', 'amplitude', 0);
sim.run(20, false);
```

The first call of `run` initializes the simulator (explicitly requested
by setting the second argument to `true`) and runs it until it reaches
simulation time `t = 10`. In this case, this is equivalent to the ten
steps that we explicitly performed in a loop above. Note, however, that
it could be a different number of steps depending on the simulator’s
`tZero` and `deltaT` parameters. The parameter `tZero` determines the
value to which the simulation time is set during initialization. The
parameter `deltaT` controls the temporal sampling: For instance, if we
set `deltaT = 0.1`, the call `sim.run(10, true)` will perform one
hundred steps, but each will only create a smaller change in the field
activation. The final state of the system will be qualitatively the
same, with some numerical differences.

In the second call of `run` in the piece of code above, we specify that
the simulation should now run until it reaches simulation time 20. The
second argument `false` indicates that the simulation should not be
re-initialized but continue from its previous state. We could also omit
this second argument here, since the `run` command does by default not
perform an initialization if the simulator is already initialized.

Finally, if you have a simulation that is connected to external programs
or hardware, you may need to close this connection when the simulation
is finished. You can do this by calling

```matlab
sim.close();
```

or by using the optional third argument of the `run` function. Both will
call the `close` function of all elements in the simulator. In our
example, this would have no effect, since these functions are all empty.
