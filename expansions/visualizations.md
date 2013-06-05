[TOC]

Creating New Visualization Classes
==================================

Visualizations are graphical elements that display aspects of the
running simulation, typically element components, but do not actively
affect the simulation in any way. Visualization classes are derived from
the abstract superclass `Visualization` and have the following general
form:

    % ExamplePlot (COSIVINA toolbox)
    %   Please provide a description of the visualization.

    classdef ExamplePlot < Visualization
      properties
        % visualization properties
      end
      
      methods
        function obj = ExamplePlot(..., position)
          % constructor
        end
        
        function obj = connect(obj, simulatorHandle)
          % connect to simulator object
        end
        
        function obj = init(obj, figureHandle)
          % initialization      
        end
        
        function obj = update(obj)
          % update
        end
      end
    end

Visualizations work largely analogous to control classes, but they do
not provide a `check` function, and their `update` function is called in
every GUI step.

Contructor
----------

Each visualization class should have a constructor to provide an easy
way for adding it to a GUI. The existing visualization classes all have
an optional last argument `position` to set the property of the same
name defined in the superclass `Visualization`. This argument allows the
user to explicitly specify a relative position of the visualization in
the figure window. Alternatively, the property is set by the
`addVisualization` method of the `StandardGUI` class to position the
visualization in the visualizations grid.

Connecting the Visualization to a Simulator
-------------------------------------------

The function `connect` is used to establish a connection between a
visualization and the simulator object, or the specific elements
components that are displayed by the visualization. This is done in a
separate function such that an existing GUI may be used with a different
simulator object than initially specified. This function should check
that the elements and components that have been specified for the
visualization do actually exist in the simulator. It should then retain
a way to access these components in the class’s internal properties
(e.g. as a handle to an element). You may also want to define a property
that keeps track of whether the control is currently connected to a
simulator or not.

Initialization
--------------

In the function `init`, the graphical elements for the visualization
object should be created (typically in the GUI main figure window, a
handle to which is provided as argument when this function is called by
the GUI class).

Update Visualization
--------------------

The function `update` is used to update what is displayed in the
visualization, such that it reflects the current state of the
simulation. This typically means to fetch the specified element
components from the simulator and update all plots. The function is
called by the GUI in each step.
