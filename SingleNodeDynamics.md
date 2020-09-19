[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### SingleNodeDynamics

**Note: This class is intended for easy visualization and analysis of a
node’s dynamic behavior (in particular for creating plots of rate of
change vs. possible activation value, showing attractors and repellors).
If you want only the basic behavior of a discrete dynamic node, use the
`NeuralField` class instead!**

#### Description

The class creates a single dynamic node with a sigmoid (logistic) output
function, tunable self-excitation and Gaussian noise:

> *τ* d*u*/d*t* = -*u* + *h* + *c*_exc *f*(*u*) + *I* + *q* *ξ*

Here, *τ* is a time constant, *u* is the node activation, *h* its
resting level, *c*<sub>exc</sub> the strength of self-excitation
(may be negative to create self-inhibition), *f* is the sigmoid output
function, *I* is the sum of external inputs, *q* is the noise level and
*ξ* random variable following a normal distribution.

In addition, the class computes the rate of change \$\\dot{u}\$ – given
the current external input – for a range of possible activation values
*u* of the node, and determines approximate attractor and repellor
states within this range (zero crossings of the rate of change). The
components provided by this class can be used in particular for plotting
the node dynamics using the `XYPlot` visualization (see
`launcherTwoNeuronSimulator` for an example of this).

#### Parameters

-   `tau` - time constant of the node dynamics

-   `h` - resting level of node activation

-   `beta` - steepness of sigmoid (logistic) output function

-   `selfExcitation` - strength of self-excitation

-   `noiseLevel` - strength of random Gaussian noise in node activation

-   `range` - two-element vector specifying the range of activation
    values for which the rate of change is computed

-   `resolution` - resolution (or actually, step size) with which the
    given range is sampled for computation of rate of change values

#### Components

-   `input` - sum of all external inputs to the node

-   `activation` - current activation value

-   `output` - current output of the node (sigmoid of the activation)

-   `h` - resting level of node activation

-   `rateOfChange` - rate of change for the node’s activation in the
    current step

-   `samplingPoints` - vector of activation values (specified by
    parameters `range` and `resolution`) for which the rate of change is
    computed

-   `sampledRatesOfChange` - vector of rates of change, computed at each
    sampling point (given the current external input to the node)

-   `attractorStates` - vector of approximate activation values within
    `range` at which attractor states exist (vector may be empty and
    change size as parameters or inputs change)

-   `attractorRatesOfChange` - vector of rates of change at the
    attractor states (same size as `attractorStates`, all values should
    be close to zero, provided for plotting attractors)

-   `repellorStates` - vector of approximate activation values within
    `range` at which repellor states exist (vector may be empty and
    change size as parameters or inputs change)

-   `repellorRatesOfChange` - vector of rates of change at the repellor
    states (same size as `repellorStates`, all values should be close to
    zero, provided for plotting attractors)

#### Inputs

The `SingleNodeDynamics` can have an arbitrary number of scalar inputs.
