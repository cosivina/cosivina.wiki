[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

XYPlot
------

The `XYPlot` visualization creates a set of axes with one or more plots
in it. The difference to `MultiPlot` is that here, both the `XData` and
`YData` of each individual plot can be specified as either the component
of some element, or as a fixed vector. This makes it possible to plot
two components against each other.

The visualization handle is obtained via the constructor call

    XYPlot(plotElementsX, plotComponentsOrDataX, ...
      plotElementsY, plotComponentsOrDataY, ...
      axesProperties, plotProperties, title, xlabel, ylabel, position)

with the following arguments:

-   `plotElementsX` - cell array with one entry for each plot: either
    the label of the element (as string) whose component should be used
    as `XData` for the plot, or an empty array `[]` if the `XData` is to
    be a fixed vector (if only a single plot is created, the cell array
    may be omitted in this and the following arguments)

-   `plotComponentsOrDataX` - cell array with one entry for each plot:
    either the component name (as string) that should be plotted for the
    specified element, or the fixed vector that should be used as
    `XData` for that plot

-   `plotElementsY` - cell array specifying the source elements for the
    plots’ `YData`, analogous to the parameter `plotElementsX`

-   `plotComponentsOrDataY` - cell array specifying the element
    components or fixed vectors to be used as `YData`, analogous to the
    parameter `plotComponentsOrDataY`

-   `axesProperties` - cell array containing a list of valid axes
    settings (as property/value pairs) that can be applied to the axes
    handle via the `set` function (optional, see Matlab documentation on
    `axes` for further information)

-   `plotProperties` - cell array of cell arrays containing lists of
    valid lineseries settings (as property/value pairs or as a single
    string specifying the line style) that can be applied to the plot
    handles via the `set` function (see Matlab documentation on the
    `plot` function for further information); the outer cell array must
    contain one inner cell array for every plot (optional)

-   `title` - string specifying an axes title (optional)

-   `xlabel` - string specifying an x-axis label (optional)

-   `ylabel` - string specifying a y-axis label (optional)

-   `position` - position of the control in the GUI figure window in
    relative coordinates (optional, is overwritten when specifying a
    grid position in the GUI’s `addVisualization` function)

As in `MultiPlot`, it is also possible to first create the visualization
without specifying the sources and properties of the individual plots
(placing empty matrices for the arguments in the constructor), and then
to add plots individually through the function `addPlot`:

    hXYP = XYPlot({}, {}, {}, {}, axesProperties, {});
    hXYP.addPlot(plotElementX, plotComponentOrDataX, ...
      plotElementY, plotComponentOrDataY, plotProperties)

Again, plots can only added *before* the visualization object itself is
added to the GUI.

#### Example

```matlab
h = XYPlot('node u', 'activation', 'node v', 'activation', ...
  {'XLim', [-10, 10], 'YLim', [-10, 10], 'Box', 'on'}, ...
  { {'bo', 'MarkerSize', 5} }, ...
  'phase plot', 'activation u', 'activation v');
```
