[Home](Home)  
[Class Reference](classReference)  
[Controls](controls)  

ParameterDropdownSelector
-------------------------

The `ParameterDropdownSelector` control creates a dropdown menu with an
accompanying text field in the GUI. The menu allows to change the values
of one or more parameters between a number of presets.

The control handle is obtained via the constructor call

    ParameterDropdownSelector(controlLabel, elementLabels, ...
      parameterNames, dropdownValues, dropdownLabels, ...
      initialSelection, toolTip, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `dropdownValues` - a numerical array or a cell array of numerical
    arrays specifying the parameter values associated with each menu
    entry; if the control is connected to a single element parameter,
    this argument should be an array with one valid parameter value for
    each item in the dropdown menu; if multiple parameters are
    connected, it should be a cell array of such arrays

-   `dropdownLabels` - cell array of strings specifying the menu items
    in the dropdown menu (optional, if not specified the
    `dropdownValues` for the first connected parameter are used as
    labels)

-   `initialSelection` - integer specifying the initial selection in the
    dropdown menu (optional, default is 1)

#### Examples

```matlab
h = ParameterDropdownSelector('p_sA', 'stimulus A', 'position', ...
  [25, 50, 75], {'left', 'center', 'right'}, 2, ...
  'position of stimulus A');
h = ParameterDropdownSelector('d_s', {'stimulus A', 'stimulus B'},...
  {'position', 'position'}, {[40, 45, 48], [60, 55, 52]}, ... 
  {'far', 'close', 'very close'}, 1, 'distance between stimuli A and B');
```