RGBImage
--------

The `RGBImage` visualization interprets a `3xMxN` matrix as an RGB image
and displays it via the Matlab `image` function. The visualization
handle is obtained via the constructor call

    RGBImage(RGBImage(imageElement, imageComponent, axesProperties, ...
      imageProperties, title, xlabel, ylabel, position))

(see above for a description of the arguments).

#### Example

    h = RGBImage('camera grabber', 'output', {'YDir', 'normal'}, {}, ...
      'camera image');
