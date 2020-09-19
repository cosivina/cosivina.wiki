[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

SurfacePlot
-----------

The `SurfacePlot` visualization diplays two-dimensional data either as a
mesh or a surface plot. The visualization handle is obtained via the
constructor call

    SurfacePlot(plotElement, plotComponent, zLim, plotType, ...
      axesProperties, plotProperties, ...
      title, xlabel, ylabel, zlabel, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `plotElement` - string specifying the label of the elements whose component
    should be plotted

-   `plotComponent` - string specifying the component name that should be plotted

-   `zLim` - range of the plot’s axes in the z-dimension

-   `plotType` - either ’mesh’ or ’surface’ (default)

-   `axesProperties` - cell array containing a list of valid axes
    settings (as property/value pairs) that can be applied to the axes
    handle via the `set` function (optional, see Matlab documentation on
    `axes` for further information)

-   `plotProperties` - cell array containing a list of valid surface
    object settings (as property/value pairs) that can be applied to the
    surface handle via the `set` function (optional, see Matlab
    documentation on the `surface` function for further information)

-   `title` - string specifying an axes title (optional)

-   `xlabel` - string specifying an x-axis label (optional)

-   `ylabel` - string specifying a y-axis label (optional)

-   `zlabel` - string specifying a z-axis label (optional)

-   `position` - position of the control in the GUI figure window in
    relative coordinates (optional, is overwritten when specifying a
    grid position in the GUI’s `addVisualization` function)

#### Example

```matlab
h = SurfacePlot('field u', 'activation', [-10, 10], {}, {}, ...
  'perceptual field', 'color', 'position', 'activation');
```
