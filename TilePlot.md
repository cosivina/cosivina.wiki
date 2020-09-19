[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

TilePlot
--------

Visualization for 3D or 4D matrices. Plots two-dimensional cuts through
the higher-dimensional matrix as individual tiles in a larger plot. The
visualization handle is obtained via the constructor call

```matlab
TilePlot(plotElement, plotComponent, inputSize, gridSize, imageRange, ...
  axesProperties, plotProperties, title, xlabel, ylabel, position)
```

with the following unique arguments (see above for a description of the
other arguments):

-   `inputSize` - size of the component to be plotted (a vector with
    three or four elements)

-   `gridSize` - two-element vector specifying the size of the grid of
    tiles to be plotted (for 3D input: product of entries must be
    greater or equal to third entry in inputSize; for 4D input: entries
    must match 3rd and 4th entry of inputSize)

-   `imageRange` - two-element vector specifying the range of the
    image’s color code

#### Example

```matlab
h = TilePlot('field u', 'activation', [sizeY, sizeX, sizeZ], [5, 5], ...
  [-10, 10], {}, {}, 'three-dimensional field');
% plots a 5x5 grid of tiles; sizeZ must not be greater than 25
```
