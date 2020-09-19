[Home](Home)  
[Class Reference](classReference)  
[Visualizations](visualizations)  

StaticText
----------

The `StaticText` visualization displays a text in the figure window. The
constructor call is

    StaticText(text, position)

with the following arguments:

-   `text` - text to be displayed (as string)

-   `position` - position of the control in the GUI figure window in
    relative coordinates (optional, is overwritten when specifying a
    grid position in the GUI’s `addVisualization` function)

#### Example

    h = StaticText('This field receives no external input.');

To place this visualization in the controls grid of a GUI:

    gui.addVisualization(StaticText('Stimulus controls'), ...
      [1, 1], [1, 1], 'control');
