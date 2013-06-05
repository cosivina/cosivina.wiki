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

-   `zLim` - range of the plot’s axes in the z-dimension

-   `plotType` - either ’mesh’ or ’surface’ (default)

-   `plotProperties` - cell array containing a list of valid surface
    object settings (as property/value pairs) that can be applied to the
    surface handle via the `set` function (optional, see Matlab
    documentation on the `surface` function for further information)

-   `zlabel` - string specifying a z-axis label (optional)

#### Example

    h = SurfacePlot('field u', 'activation', [-10, 10], {}, {}, ...
      'perceptual field', 'color', 'position', 'activation');
