[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

KernelPlot
----------

The `KernelPlot` visualization is used to plot an interaction kernel. It
can combine different kernels and global interaction strengths into a
single correctly aligned plot: Local interaction kernels are all
centered at zero along the x-axis, capped or padded with zeros as
necessary on both sides to match the specified `kernelRange` for the
plot, and added up. Global components of interaction kernels are added
globally to the plot. The visualization handle is obtained via the
constructor call

    KernelPlot(plotElements, plotComponents, kernelTypes, plotRange, ...
      axesProperties, plotProperties, title, xlabel, ylabel, position)

with the following arguments:

-   `plotElements` - string or cell array of strings specifying the
    elements that contribute to the plotted interaction kernel

-   `plotComponents` - string or cell array of strings (with one entry
    for each plot) listing the component names for the specified
    elements; one pair of entries from `plotElements` and
    `plotComponents` fully specifies one contribution to the plotted
    interaction kernel

-   `kernelTypes` - cell array of strings, with one entry of either
    `’local’` or `’global’` for each entry in `plotElements`

-   `plotRange` - scalar value determining to which range (positively
    and negatively from zero) the kernel should be plotted

-   `axesProperties` - cell array containing a list of valid axes
    settings (as property/value pairs) that can be applied to the axes
    handle via the `set` function (optional, see Matlab documentation on
    `axes` for further information)
	
-   `plotProperties` - cell array containing a list of valid lineseries
    settings (as property/value pairs or as a single string specifying
    the line style) that can be applied to the plot handle via the `set`
    function (optional, see Matlab documentation on the `plot` function
    for further information)
	
-   `title` - string specifying an axes title (optional)

-   `xlabel` - string specifying an x-axis label (optional)

-   `ylabel` - string specifying a y-axis label (optional)

-   `position` - position of the control in the GUI figure window in
    relative coordinates (optional, is overwritten when specifying a
    grid position in the GUI’s `addVisualization` function)

#### Example

```matlab
h = KernelPlot({'u -> u', 'u -> u'}, {'kernel', 'amplitudeGlobal'}, ...
  {'local', 'global'}, 50, {'YLim', [-1, 1]}, {'r-', 'LineWidth', 2}, ...
  'kernel plot', 'distance in feature space', 'interaction weight');
```
