[Home](Home)  
[Class Reference](classReference)  
[Controls](controls)  

PresetSelector
--------------

The `PresetSelector` control loads full parameter settings for the model
from one of a set of predefined parameter files. The control consists of
a dropdown menu to select a parameter file (which may be listed with a
descriptive label) and a confirmation button. When the button is
pressed, the parameter file connected to the currently selected entry in
the dropdown menu is loaded.

Note: Loading from a parameter file will re-initialize the simulation.
The control handle is obtained via the constructor call

    PresetSelector(controlLabel, controlledObject, filePath, presetFiles, 
      presetLabels, toolTip, position)

with the following unique arguments (see above for a description of the
other arguments):

-   `controlledObject` - the object that performs the loading operation,
    which is always the GUI that the control is part of

-   `filePath` - string specifying a common relative or absolute path
    for all parameter files (may be empty if files are located in
    different folders)

-   `presetFiles` - cell array of strings containing the file names (or
    complete paths) for the parameter files

-   `presetLabels` - cell array of strings containing a label for each
    parameter file to be shown in the dropdown menu (optional, by
    default the filenames are used as labels)

#### Example

```matlab
h = PresetSelector('Select', gui, 'presetsOneLayerField/', ...
  {'stabilized.json', 'selection.json', 'memory.json'}, ...
  {'stabilized', 'selection', 'memory'}, ...
  'Load pre-defined parameter settings');
```
