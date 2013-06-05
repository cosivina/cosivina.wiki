SlicePlot
---------

The `SlicePlot` visualization plots one-dimensional slices (rows or
columns) taken at specified positions from one or several
two-dimensional input matries.

The visualization handle is obtained via the constructor call

    SlicePlot(plotElements, plotComponents, plotSlices, ...
      sliceOrientations, scales, plotOrientation, ...
      axesProperties, plotProperties, ...
      title, xlabel, ylabel, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `plotElements` - string or cell array of strings listing the labels
    of the elements from which slices should be plotted

-   `plotComponents` - string or cell array of strings listing the
    component names from which slices should be plotted for the
    specified elements; one pair of entries from `plotElements` and
    `plotComponents` fully specifies the source data for one set of
    slice plots `plotSlices` - integer vector or cell of integer vector,
    specifying for each entry in `plotElements` a set of indices of the
    rows or columns that should be plotted `sliceOrientations` - string
    or cell array of strings with each entry either ’horizontal’ or
    ’vertical’, specifying the slice orientation (rows or columns) for
    each entry in `plotElements`

-   `scales` - scalar or numeric vector specifying a scaling factor for
    each set of slices (optional, by default all scaling factors are 1)

-   `plotOrientation` - string specifying the orientation of all plots,
    should be either `horizontal` (default) or `vertical`; for
    horizontal plots, the slices are used as `YData` of the plot, for
    vertical plots they are used as `XData`; the data for the respective
    other axis is fixed and can be set in the `plotProperties` argument

#### Example

    h = SlicePlot('field u', 'activation', [25, 50, 75], 'horizontal', ...
       1, 'horizontal', {'YLim', [-10, 10]}, {{'r-'}, {'g-'}, {'b-'}}, ...
      'three slices through field u', 'field position', 'activation');
