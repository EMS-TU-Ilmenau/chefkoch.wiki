# Structures of Chefkoch

Chefkoch is a scientific workflow tool that allows the evaluation of circle-free and directed computational graphs in a way that ensures full consistency and integrity checking of computation results down to the level of raw input data and process definition.

A special focus relies on readability, ease of use and reusability. Especially to allow the latter, chefkoch introduces a computation graph model that supports multiple hierarchy levels through an interface level at each computation node (called *step* in chefkoch slang).

---
## Hierarchy and Namespaces
---

Things tend to get quite confusing very quickly when dealing with multi-level hierarchical structures and multiple things with the same name. Therefore, chefkoch operates on a single hierarchy level at any given time, that is described by a single circle-free and directed computation graph, called the *recipe*.

All nodes of the computation *recipe* (further referred to as *steps*) and all edges (called *items* or *parameters*, see below for the difference) are uniquely named in one single namespace per recipe.

Multiple levels of hierarchy are supported by allowing the use of another chefkoch recipe (*sub-recipe*) as one *step* of the outer *recipe*. Reuse of both, recipe and step definitions, is achieved by explicitly mapping edge names of a recipe to the names of a subrecipe. For the sake of generality, a single computation operation (called a *step*) may be regarded as acting just like a atomic sub-recipe in itself.

---
## Building blocks of chefkoch

---
### Step

A step is a node in the recipe graph that resembles one processing operation with multiple named inputs and multiple named outputs (yields). The purpose of interface naming is to ensure that operands may not implicitly be swapped due to forgotten arguments or revised argument ordering by explicitly assigning each input argument and output a unique name. This way, an easy path to future compatibility and portability of recipes and step implementations is provided.

Three different kinds of setps can be distinguished, which differ slightly in their operation:

 1. **A python function node**
    The python script takes multiple named inputs and provides multiple named outputs.

 2. **A shell script node**
    The shell script node serves 

 2. **A subrecipe**

---
### Item

An item is a piece of data, which acts either as an input to or as an output of a step. In the framework of the cooking analogy this resembles any intermediate byproduct or endproduct that can be cooked by executing steps of the recipe. Each item has a unique name in the shared recipe namespace and must be managed or accessed by the fridge.

Alongside any item a set of metadata will be stored in a `.json` file of same name, that lists all resources, items or parameters that were used to produce this particular item. Usually the chefkoch core module and the fridge ensure that the particular filename contains the hash of this metadata `.json` file, to make sure this information is propagated in following references to this particular item, called a *variant*.

Regarding the data format, that can be stored as an item, there are no restrictions (yet).

---
### Resource

Resources are similar to the raw ingredients to a recipe, except as these serve as basic dependencies of the recipe and will be treated slightly differently by the fridge regarding .

---
### Fridge

The fridge is a cache that stores all items or steps that are used in chefkoch with metadata that desribes where this data came from, how it was generated or which parameters and other items or steps were used to generate this element.

Elements (items *and* steps) may only be retrieved via the fridge. If an item represents some raw input resource, chefkoch must ensure that an entry in the fridge is generated for this resource. This way it is ensured that metadata also exists for input resources.

Currently, it is not absolutely clear how hash-checking of the full resource data chunk can be avoided every time chefkoch is executed. One promising approach is to make full checking dependent on READ-ONLY or ARCHIVE flags of the file itself, i.e. if these flags are set, these files are considered unchanged.

Another approach is to allow freezing resources and steps (i.e. for archiving or publishing purposes) by hard-embedding data hash information into the references to these elements in the recipe. This could be implemented as an explicit operation from the command-line.

Still another open problem is how to deal with undeterministic data (that changes upon every iteration). One approach is to collect this data either only once or every time. Other ideas?

The fridge stores the elemets it contains in the `fridge` directory of the main directory, unless specified otherwise by the cheffile. This directory contains one subdirectory for every step- or item-related entry in the recipe namespace. These directories will in turn contain the actual variants of each item or step, depending on the metadata of all resources or items that were used to *cook* this item.

---
### Parameter

A parameter is a special type of item that can have a variation of different values. Each step that has one or multiple Parameters of at least two variants each will be executed for all possible permutations of all parameters, resulting in multiple variants

---
### Recipe

A recipe is an immutable representation of the full compute graph of the intended operation, defining steps as the nodes of that graph and their inputs and outputs as the edges connecting them.

The definition of a recipe contains the following definitions, that usually are defined in the recipe file (see below):

 1. Mapping of a code resource to all the steps required by this recipe. These resources will always be hashed and verified during preparation of the recipe.

 2. Mapping of step input names and step output names to the recipe namespace

 3. A definition of a flavour. The flavour may be stored or handled separately from the recipe as a separate flavourfile, or it might be redefined via the cheffile or command line interface.

---
### Flavour

As is true for cooking, most pizza are baked using the same, simple steps. However, the wide range of gustatoric nuances is achieved through slight *variations* during the process itself, affecting taste and texture of the resulting dish greatly.

In this conceptual similarity, the *flavour* definition of a chefkoch *recipe* relates to variations of a set of *parameters*.

---
### Kitchen

Further, baking many different types of pizza with different flavours might take a time if only one *worker* -- or (food-)"processor" if you like -- cooks them one after another. If you have multiple ovens or workers at your disposal, parallelization is desireable.

In the spirit of this metaphore, you might aim to scale the execution of a computation graph to multiple processor cores (or even machines in a compute cluster) easily upon availability. Therefore, everything that relates to computation resources and scheduling a cooking session

---
# Definition and Configuration
---

Due to differences in feature sets, as the format for all user-inputable configurations YML was chosen, due to its capabilities to set (and reuse) anchors and for its support of comments. All machine-output formats (i.e. item and resource metadata) will be written as JSON.

---
### Recipe, Resource, Flavour and Kitchen Definition

The cheffile is a YML file containing sections for the definition of:

 1. **recipe**

    Before cooking, chefkoch checks the defined recipe for consistency and makes sure that all resources (especially step code resources) are present and consistent.
 
 2. **resources**

    Before cooking, chefkoch checks the availability (and optionally consistency) of the resources.
 
 3. **flavour**

    See above.
 
 4. **kitchen**
 
    See above.

 5. **options**

    Serves as a collection pool for runtime arguments, switches or options. Can be extended or overwritten by additional Command-Line arguments

Please not that every section may be replaced by the definition of a single filename that shall be loaded instead for this section. The corresponding section title must be given in the linked file, too, e.g. a kitchenfile must contain a section named `kitchen:`.

By default chefkoch assumes all configuration is stored in a file named `cheffile`. This assumption may be overridden via the command line.

**`cheffile:`**
```
options:
    some_switch: True
    another_switch: False
    the_answer: 42

resource:
    raw_data: resource/raw_data.npy
    tex_paper: resource/paper

flavour: flavour.yml

kitchen: kitchenfile.yml

recipe:
    compute_a:
        type: python
        resource: steps/dosomething.py
        inputs:
            data: raw_data
            some_parameter: y
        
        outputs:
            result: z
    
    render_figure_z:
        type: python
        resource: steps/render_figure.py
        inputs:
            data: z
        
        outputs:
            result: figure_z

    compile_latex:
        inputs:
            1: tex_paper
        
        outputs:
            1: paper

        type: shell
        resource: steps/compile_latex.sh
        inputs: 

link:
    figure_z: results/figures/figure_z.pdf
    paper: results/paper.pdf
```

TODO: A comprehensive definition of possible options here.

**`flavour.yml:`**
```
flavour:
    num_lambda:
        # These entries are the entries in the Configuration object:
        - range_low: {type: log, start: 1e-3, stop:1e3, count=7}
        - range_high: {type: log, start: 1e7, 1e19, count= 5}
        - range_lin: {type:lin, start: 8, stop:12, step: 1}
    # exemplary entry in the corresponding FlavourShelf 'num_N': [1e-3, 0.01, 0.1, 1., 8, 9, 10., 11, 12, 100., 1e3, 1e7, 1e10, 1e13, 1e16, 1e19]

    num_N:
        # These entries are the entries in the Configuration object:
        type: lin
        start: 10
        stop: 20
        step: 2
    # exemplary entry in the corresponding FlavourShelf 'num_N': [10, 12, 14, 16, 18, 20]

    num_K:
        # These entries are the entries in the Configuration object:
        - 1
        - 2
        - 3
        - 7
        - 8
    # exemplary entry in the corresponding FlavourShelf 'num_K': [1, 2, 3, 7, 8]

    algorithm:
        # These entries are the entries in the Configuration object:
        - BP
        - OMP
        - ISTA
        - FISTA
        - TWISTA
    # exemplary entry in the corresponding FlavourShelf 'algorithm': ['BP', 'OMP', 'ISTA', 'FISTA', 'TWISTA']

    TBC from current definitions
```

TODO: A comprehensive definition of possible options here.

**`kitchen.yml:`**
```
kitchen:
    stove:local
```

TODO: A comprehensive definition of possible options here.

---
## Getting started: What chefkoch does upon invokation
---

1. **Load the Configuration**
    1. Create an empty Configuration object, this object already contains the default values for all configuration options that have default values (i.e. {'cheffile': './cheffile'})
    2. Parse the fixed command line arguments for the cheffile definition (i.e. '--cheffile')
    3. Extend the configuration object by the contents of the cheffile
    4. Parse thefixed command line arguments for the "other" file definitions (those that can be defined as links within the cheffile), (i.e. 'kitchenfile', 'flavourfile', ...)
    5. Extend the configuration object by the contents of any linked file in the first level of the configuration
    6. Parse any other fixed command line arguments (those that have single-dash or double-dashes upfront their argument name)
    7. Parse any other command line arguments (additional options)

*Now, chefkoch knows all settings explicitly from the in-memory Configuraition objects. There are no links to any configuration files whatsoever that might impact what chefkoch does from now on (except throwing exceptions if something is inconsistent). Chefkoch is now in the "spoiled-child"-operation mode.*

2. **Populate the Fridge**
    1. Create a Fridge object
    2. For every resource entry in Configuration.resources, create an ItemShelf and create a Resource object for each file in the resource definition
    3. For every Flavour entry in Configuration.flavours, evaluate the explicit list of parameter variations from the configuration entries and create a FlavourShelf with this explicit list
    4. For every Recipe entry (these represent steps!) in Configuration.recipe, create an ItemShelf and create a Resource object for each of the step source definition files
       Example: (see above) `Configuration.recipe.compute_A.resource` points to the source code for this recipe. This file will be processed just as a regular resource (code file will be hashed and added to the ItemShelf for this resource accordingly)
    5. 

*Now the Fridge contains Shelves for all resources and flavours and the entries in those shelves completely define the scope of flavours permutations (we'll need that later on). To be explicit: Every flavour is fully defined from the permutation of the FridgeShelf entries contained herein.*

3. **Create the Recipe object**
    1. Create a Recipe object based on the COnfiguration object and the freshly populated Fridge object. During the Instantiation of the Recipe object, the elements of the `Configuration.recipe` section will be iterated multiple times:
    2. Create a list of all result names (i.e. the outputs of each step). Throw an exception if any one of those step result names is already present in the Fridge as a FridgeShelf (that means that there would be wither a resource, step or parameter of exactly this name). Create an empty (we'll populate it later) ItemShelf for each of those names, just to catch if there are multiple output definitions (results)
    3. Scan all input names in `Configuration.recipe` entries. Throw an exception if for any name NO Shelf in the Fridge exists
    4. Scan the definition of the Recipe for circles (a circle occurs if an output is also input to itself or one if its prerequisite results)

4. **Create a Plan**
    - Maria's implementation (please extend from our previous discussion when there are holes in the explanation here)
    - The Plan is created based on the list of target names
    - Based on the Recipe a list of consecutive jobs must be created (no permutations so far, just a simple list)
    - This list is now run multiple times and for all entries, where we already have fully populated Shelves (where there are entries in the shelves for all input definitions and none of the shelves are empty), create Result objects in each ItemShelf container that corresponds to one output of this step. Here, permutations of input steps will be considered, so the set of all Result objects that can be generated from the permutation of the set of different input values will be directly considered.
    - For each created Result object, a JSONContainer will be created that directly maps the Input name to the explicit Item identity (FridgeShelf.name + Item.name). This ensures that we know exactly on which prerequisites any given Result was generated from. The hash of this JSONContainer is the identifier of the Result object in the ItemShelf corresponding to the output.
    - While this interation takes place, add all created Result objects to the job list of the Plan in order of creation.
    - Repeat until the list does not shrink anymore: With every scan through the list there should be more and more complete entries and more and more Result objects.

5. **Instantiate the Scheduler and execute the Plan**
*I love it when a plan comes together -- Hannibal Smith (The A-Team)*
    1. tbd

---
## The Command-Line Interface 
---

The Command-Line-Interface (CLI) is organized as a set of subcommands operating on the central definition in the cheffile as described. Options set in configuration files may be overwritten by command line options. Chefkoch shall behave consistently equal regardless of where an option was set. Chefkoch shall also be verbose about which options were digested (and which not), so extensive logging is desired.

---
## Directory Structure
---

 * All resources (data, code and parameterization) shall reside within the main working directory  

```
/
|-- cheffile
|-- [optional] recipe
|-- [optional] kitchenfile
|-- [optional] flavourfile
|-- [optional] resourcefile
|-- [optional] optionfile
|-- cheffile.log
|-- fridge
|   |-- compute_a
|   |   |-- 4b800a27 --> /steps/dosomething.py
|   |   |-- 4b800a27.json
|   |-- compile_latex
|   |   |-- 82bba098 --> /steps/compile_latex.sh
|   |   |-- 82bba098.json
|   |-- figure_z
|   |   |-- 4b800a27
|   |   |-- 4b800a27.json
|   |   |-- 4b800a27.log
|   |-- paper
|   |   |-- 86eaa918
|   |   |-- 86eaa918.json
|   |   |-- 86eaa918.log
|   |-- tex_paper
|   |   |-- 0029ffbe (tar-ball, basierend auf /resources/tex_paper)
|   |   |-- 0029ffbe.json
|   |-- raw_data
|   |   |-- 31778bfc --> /resources/raw_data.npy
|   |   |-- 31778bfc.json
|   |-- render_figure_z:
|   |   |-- bffc8273 --> /steps/render_figure.py
|   |   |-- bffc8273.json
|   |-- z
|       |-- 5591b00c
|       |-- 5591b00c.json
|       |-- 5591b00c.log
|-- resources
|   |-- raw_data.npy
|   |-- paper
|       |-- paper.tex
|       |-- paper.bib
|-- results
|   |-- figures
|   |   |-- figure_z.pdf --> /fridge/figure_z/4b800a27
|   |-- paper --> /fridge/paper/86eaa918
|-- steps
    |-- compile_latex.sh
    |-- dosomething.py
    |-- render_figure.py
```

