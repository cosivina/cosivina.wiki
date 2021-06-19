[Home](Home)  
[Class Reference](classReference)  
[Elements](elements)  

### LFP

#### Description

Element that computes an estimate of a local field potential at fixed 
time intervals, and stores a running history of these values. The local 
field potential is computed as the sum of the mean absolute values of all 
inputs to this element, reflecting the total synaptic input to e.g. a 
population of neurons. 

Typically, the LFP is computed for one neural field in the same 
architecture, the inputs to the LFP should match the inputs of that field.
To facilitate this, this element has an alternative constructor that
duplicates the inputs of another element in the architecture (see below).

**WARNING** - No elements that combine positive and negative inputs (such
as MexicanHatKernel or LaterlInteractions) should be used in conjunction 
with the LFP element, since these do not allow proper computation of the 
total LFP signal.



#### Parameters

-   `timeSlots` - number of time steps that are stored that are stored in
	the running history

-   `interval` - interval between storing times (a new input is stored
     if simulation time modulo interval is zero)

#### Components

-   `output` - row vector of stored LFP values, with most recent value at 
    position 1
-	`flipoutput` - the same vector flipped, with the oldest value at 
	position 1

#### Inputs

The `LFP` element may have an arbitrary number of inputs with arbitrary 
sizes.

#### Alternative constructor call

To automatically add all inputs from another element as inputs to a 
newly generated LFP element, use 
`LFP(label, timeSlots, interval, sim, targetLabel)` with arguments

-	`sim` - the `Simulator` object to which the element is added
-	`targetLabel` - label of the element whose inputs should be
	duplicated

When using this constructor, typically no further inputs should be 
defined in the `Simulator.addElement` method. The `LFP` should be 
added in this way only after all the inputs to the template element 
have been added to the `Simulator`.
