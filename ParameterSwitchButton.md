[Home](Home)  
[Class Reference](classReference)  
[Controls](controls)  

ParameterSwitchButton
---------------------

The `ParameterSwitchButton` control creates a labeled toggle button
(i.e. the button toggles between pressed and not pressed when clicked).
This control can switch the values of one or more parameter between two
predefined values. Note: The state of the button is not adjusted when
the controlled parameters are changed via another control or the
parameter panel. The button’s state does therefore not necessarily
reflect the current parameter values.

The control handle is obtained via the constructor call

    ParameterSwitchButton(controlLabel, elementLabels, parameterNames, 
      offValues, onValues, toolTip, pressedOnInit, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `offValues` - scalar or vector specifying for every connected
    element parameter the value it should take while the button is not
    pressed

-   `onValues` - scalar or vector specifying for every connected element
    parameter the value it should take while the button is pressed

-   `pressedOnInit` - specifies whether the button should be in the
    pressed or not pressed state on initialization of the GUI (default
    is false)

#### Example

```matlab
h = ParameterSlider('h_u', 'field u', 'h', [-10, 0], '%0.1f', 1,
  'resting level of field u');
```
