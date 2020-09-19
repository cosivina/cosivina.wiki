[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ImageLoader

#### Description

Loads images from file, allows switching between different images.

#### Parameters

-   `fileNames` - cell array of file names; in the constructor a
    separate string `filePath` can be provided as common path to the
    image files

-   `size` - size of output image; loaded images are resized if their
    size does not match this value

-   `currentSelection` - index of the currently selected image file

#### Components

-   `image` - RGB image of size `[size(1), size(2), 3]`


