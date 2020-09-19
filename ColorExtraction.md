[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### ColorExtraction

#### Description

Extracts regions of salient color information from an RGB image. The
steps of the color extraction are as follows:

-   the region of interest is horizontally resized to match the
    specified horizontal output size (the vertical size of the region of
    interest remains unchanged), and transformed into HSV color space

-   pixels are determined that exceed a specified saturation and value
    threshold, and classified according to their hue value into a number
    discrete colors

-   the pixels are summed up vertically to determine for each horizontal
    position the number of salient pixels of each color

The result is a matrix of size `[nColors, NX]`, where each row yields
the distribution of salient color pixels over the horizontal axis of the
region of interest.

#### Parameters

-   `roi` - region of interest in the image, within which regions of
    salient color are extracted; in the constructor, this region is
    defined by two arguments `imageRangeX` and `imageRangeY`, giving the
    horizontal and vertical extent of the roi as a two-element vector in
    pixels of the input image

-   `size` - size of the produced matrix, with `size = [nColors, NX]`

-   `hueToIndexMap` - matrix specifying which ranges of hue values are
    mapped onto which discrete colors; the matrix has the form

        [hueMin_1, hueMax_1, colorIndex_1; ...
         hueMin_2, hueMax_2, colorIndex_2; ...]

    where each `[hueMin, hueMax]` pair defines a range in hue values,
    and `colorIndex` is the row in the output matrix to which this color
    range is counted; multiple ranges of hue values may be mapped to a
    single `colorIndex`; the total range of hue values is [0, 1]

-   `saturationThreshold` - saturation threshold in HSV color space for
    a pixel to be counted toward any of the colors; the total range of
    saturation values is [0, 1]

-   `valueThreshold` - value threshold in HSV color space a for pixel to
    be counted toward any of the colors; the total range of value values
    is [0, 1]

#### Components

-   `output` - matrix of salient color distributions

#### Inputs

The `ColorExtraction` element takes as input one RGB image (matrix of
size [M, N, 3]). The specified `roi` has to be within the bounds of this
image.
