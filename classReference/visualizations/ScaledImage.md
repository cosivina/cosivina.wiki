ScaledImage
-----------

The `ScaledImage` visualization plots two-dimensional data using the
Matlab `imagesc` function. The visualization handle is obtained via the
constructor call

    ScaledImage(imageElement, imageComponent, imageRange, axesProperties, ...
      imageProperties, title, xlabel, ylabel, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `imageElement` - label of the element whose component should be
    visualized

-   `imageComponent` - name of the element component that should be
    plotted

-   `imageRange` - two-element vector specifying the range of the
    image’s color code

-   `imageProperties` - cell array containing a list of valid image
    object settings (as property/value pairs) that can be applied to the
    image handle via the `set` function (optional, see Matlab
    documentation on the `image` function for further information)

#### Example

    h = ScaledImage('field u', 'activation', [-10, 10], ...
      {'YDir', 'normal'}, {}, 'perceptual field', 'position', 'color');
