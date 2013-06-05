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

with the following unique arguments (see above for a description of the
other arguments):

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

-   `plotProperties` - cell array containing a list of valid lineseries
    settings (as property/value pairs or as a single string specifying
    the line style) that can be applied to the plot handle via the `set`
    function (optional, see Matlab documentation on the `plot` function
    for further information)

#### Example

    h = KernelPlot({'u -> u', 'u -> u'}, {'kernel', 'amplitudeGlobal'}, ...
      {'local', 'global'}, 50, {'YLim', [-1, 1]}, {'r-', 'LineWidth', 2}, ...
      'kernel plot', 'distance in feature space', 'interaction weight');
