[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### CameraGrabber

#### Description

Retrieves a new image from a connected camera in every step. Note: This
class is specific for the cameras used at the INI and requires
additional mex files to provide the actual link to the hardware.

#### Parameters

-   `device` - device number for the connected camera (typically 0 or 1)

-   `size` - size of the produced image; the image taken from the camera
    is resized if the sizes do not match

#### Components

-   `image` - RGB image of size `[size(1), size(2), 3]`


