### MemoryTrace

#### Description

A memory trace for a dynamic neural field of any size and
dimensionality, or for a set of dynamic nodes. The memory trace is
typically operated with a significantly higher time constant (i.e.
slower dynamics) than a field. It typically receives the output of a
neural field as input *I*. If the input at any point exceeds a specified
threshold *θ*, the memory trace is updated according to the rule

\$\\dot{m}(x) = \\left\\{
  \\begin{array}{cl}
    \\frac{1}{\\tau\_{build}} (-m(x) + I(x)), & \\mbox{if } I(x) \> \\theta \\\\
    \\frac{1}{\\tau\_{decay}} (-m(x)), & \\mbox{else}
  \\end{array}\\right.\$

If the input is below *θ* everywhere, the memory trace does not change.

#### Parameters

-   `size` - size of the memory trace

-   `tauBuild` - time constant for the accumulation of the memory trace

-   `tauDecay` - time constant for the decay of the memory trace

-   `threshold` - threshold applied to the input to determine whether
    and where a memory trace should accumulate

#### Components

-   `output` - memory trace

-   `activeRegions` - regions in the current input that exceed the
    threshold (binary vector/matrix of the same size as the input)

#### Inputs

The `MemoryTrace` must have exactly one input whose size matches the
element’s `size` parameter.
