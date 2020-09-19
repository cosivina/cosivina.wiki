[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

TimeDisplay
-----------

The `TimeDisplay` visualization prints the current simulation time. The
constructor call is

    TimeDisplay(caption, units, valueFormat, position)

with the following arguments:

-   `caption` - string printed before the simulation time (optional,
    default is ’Simulation time: ’)

-   `units` - string printed after the simulation time (optional, empty
    by default)

-   `valueFormat` - string specifying the number format in which the
    simulation time is displayed (optional, see the Matlab documentation
    of the fprintf function for help on constructing that string)

-   `position` - position of the control in the GUI figure window in
    relative coordinates (optional, is overwritten when specifying a
    grid position in the GUI’s `addVisualization` function)

#### Example

```matlab
h = TimeDisplay('Time: ', ' s', '%0.1f');
```

To place this visualization in the controls grid of a GUI:

```matlab
gui.addVisualization(TimeDisplay(), [1, 1], [1, 1], 'control');
```