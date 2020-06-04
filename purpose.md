## What is chefkoch?
Chefkoch is a tool for implementing and executing scientific workflows.

## Main Features
 - Execute scientific workflows that can be represented by cycle-free graph
    - Nested hierarchical execution of workflows
    - Easy scaling from local process to large-scale batchjob engines
    - Easy reuse of partial workflows for general or specific use cases
    - Incrementally resume unfinished (or errored) workflow runs
    - Update output and intermediate results when data, parameter, workflow or code changes
 - Produce outputs (and intermediate results) based on variations of input parameters
    - Reuse shared intermediate results through a consistency-based caching scheme
    - Reproducibility-, Consistency and Integrity checking of final outputs
    - Detect mismatches in resources such as raw input data, changed parameters and -code
 - Full control over all features both from Command-Line and script-level
 - Logging and Debugging functionality at both, workflow- and individual step execution level
 - Applications:
    - Efficient completion of parameter studies
    - Large-scale data processing
    - Toolchain management

## Key Components (Nomenclature)

A catchy project name, and a consistent namespace for its subcomponents, contributes to intuitively understanding purpose and ways interaction of each subcomponent. An overall quite closely fitting analogy to scientific workflows is the field of large-scale cooking. Here too, a recipe guides the general execution path of a series of steps to produce a final output, which can be customized by a set of parameters.

A catchy name for the project understanding for each subcomponent just by t
