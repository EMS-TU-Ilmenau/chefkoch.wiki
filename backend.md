# Backend



```python
class A(object):
    def __getattr__(self, key):
        return "bla" + key

    def __getitem__(self, key):
        return "foo" + key

>>> inst = A()
>>> inst.blub
blablub
>>> inst['bar']
foobar
```


```mermaid

classDiagram

class Chefkoch {
    <<Main instance>>
    path : str
    cheffile: YAMLContainer
    fridge : Fridge
    recipe : Recipe
    plan : Plan
    configuration : Configuration
    logger : Logger (mainlogger)
    corelogger: Logger
    scheduler : Scheduler
    __init__(firstpath, arguments)
    cook(*targets) 
    
}
Fridge --> Chefkoch
Plan --> Chefkoch
Recipe --> Chefkoch
Scheduler --> Chefkoch
Logger --> Chefkoch
Configuration --> Chefkoch

class Fridge {
    chef : Chefkoch
    basePath : str
    items : map of Shelf
    logger : Loggerr of fridge-module
    __init__(chef, config, basePath, logger) Instantiate Directory as Fridge
    update() Update the internal item map
    makeDirectory(path) creates the directories
    makeResources(Resources, recipe(bool)) creates the resources
    makeFlavours(flavours) creates the flavours
    makeItemShelves(outputs) creates the Itemshelves
    getItem(name) get a specific item
    getShelf(name) get a specific shelf
}
Shelf --> Fridge : map

class Shelf {
    <<abstract base class>>
    fridge : Fridge
    name : str
    items : map (?)

    __init__(self, fridge, name)
    __len__()
    __next__()
    __iter__()
}
FlavourShelf --|> Shelf
ItemShelf --|> Shelf

class FlavourShelf {
    <<of Shelf>>
    ranges(f) translates log/lin-range-entries into valuelists
    makeFullList(Flavours) parses flavour dictionary and transalates to values
    printFlavour()

}
Resource --> FlavourShelf : as list object

class ItemShelf {
    <<of Shelf>>
    <<was: FridgeShelf>>
    find() find certain item in fridgeshelf
    addItem(item) adds item to shelf
}
Item --> ItemShelf : map


class Item {
    <<abstract base class>>
    shelf : shelf of item
    dependencies : dependencies of item
    createHash() Create a has file for the main file object
    checkHash() Check if the hash file is 
    check() Check if the file and its reflog exists and if the reflog itself is uncanged (hash check)
}

Resource --|> Item
Step --|> Item
Result --|> Item

class Result {
    <<of Item>>
    result: result of step
    __init__(fridge, name, ...)
}
JSONContainer --> Result
Logger --> Result

class TarBall {
    <<of Resource>>
    __init__(filename, listing)
    pack(filename, files)
}

class Resource {
    <<of Item>>
    shelf : shelf of item
    path : path to ressource
    type : type of items
    resourceHash : hash of used resource
    createHash() creates a hash over the given resource
    getContent(self) returns correct data type

}
TarBall --|> Resource

class StepBuiltIn {
    <<abstract class of Step>>
}


class StepResource {
    <<abstract class of Step>>
    resource : Resource
    logger : logger for a step
    __init__(shelf, dependencies, logger)
    executeStep() executes the correct step
}
StepShell --|> StepResource
StepPython --|> StepResource
StepSubRecipe --|> StepResource

class StepShell {
    <<of Step>>
    script : path to script
    __init__(shelf, dependencies, logger)
    executeStep()
}
StepResource --> Resource

class StepPython {
    <<of Step>>
    module: Module loaded to execute
    found : indicates if "execute"-function exists in module
    __init__(shelf, dependencies, logger)
    executeStep()
}

class StepSubRecipe {
    <<of Step>>
}

class StepBuiltInCollect {
    <<of StepBuiltIn>>
}
StepBuiltInCollect --|> StepBuiltIn

class Step {
    <<abstract class of Item>>
    mapping : dependencies
}
StepResource --|> Step
StepBuiltIn --|> Step
Result --> Step

class JSONContainer {
    !!! Is Read-Only if filename is specified
    __init__(filename=str, data = dict) Create Container or load JSON from file
    __getitem__(item) Return element
    __setitem__(key, values) Add an element
    save(filename) saves dict to a given name
    hash() computes hash over dict
    merge(container) merges data with information form oter container
}

class Configuration {
    <<of YAMLContainer>>
    items : map of configuration items
    __init__(container, path, arguments) Load configuration
    __getitem__(keyname) Retrieve a configuration item
    output(filename) save data
}

class YAMLContainer {
    !!! Is Read-Only
    filename : str
    __init__(filename) Read YAML configuration
    __getitem__(item) Return element or subcontainer
    __hasattr__(name) Check if YAML contains an item of given name
    items : map of object
}
Configuration --|> YAMLContainer

class Plan {
    recipe : Recipe
    jobs : list of Result
    __init__(recipe, *targets)
}
Result --> Plan : list
Scheduler --> Plan

class Recipe {
    chef : Chefkoch
    filename : str
    names : list of str
    steps : list of str
    __init__(filename) Load Recipe from file
}
Plan --> Recipe

class Logger {
    __init__(options, path) : Creates basic logger
    logspec(name, filename): specifies a certain logger
    loglevel(level)
}

class Scheduler {
    chef : Chefkoch
    plan : Plan
    workers : list of Worker
    __init__(chef, Plan)
    update() Update current status of scheduler
}
Worker --> Scheduler : list

class Worker {
    scheduler : Scheduler
}

```

### component Diagram
WIP
<img src="./Grafik/test.svg" width="2000"/>
nochmal weiter abstrahierte Darstellung des Systems

### Core
```mermaid

classDiagram

class Chefkoch {
    <<Main instance>>
    cheffile : cheffile in YAML-Container
    configuration : Configurations
    logger : main Logger-instance
    fridge : Fridge
    recipe : Recipe
    plan : Plan
    scheduler : Scheduler
    cook(*targets) 
    __init__(firstpath, arguments)
    
}

class Configuration {
    <<of YAMLContainer>>
    items : map of configuration items
    file : container for information
    __init__(container, path, arguments): Load configuration
    __getitem__(keyname):  Retrieve a configuration item
    output(filename) : allows save configuration to a json-File
}
Configuration "1" --* "1" Chefkoch

class Logger {
    options : options
    path : the path to main-directory
    __init__(options, path) Create a logfile and use this container for logging
    logspec(name, filename) : newLogger
    loglevel(level) : logLevel
}
Logger "1" --* "1" Chefkoch

class Whitelist {
    __init__(*whitelist)
    filter(record): filters the entries
}
```

### Recipe
``` mermaid
classDiagram

class Recipe {
    nodes: List of Node
    __init__(nodelist) Load Recipe from file
    __getitem__(item)
    inputIsOutput(input)
    inputIsValid(input)
    inputIntegrity()
    findCircles()
    recursiveDFS(node, nodesOnTheWay)
}
Plan --> Recipe
Node --> Recipe

class Plan {
    recipe : Recipe
    jobs : list of Result
    __init__(recipe, *targets)
}
Result --> Plan : list
Scheduler --> Plan

class Name {
    def __init__(name)
    def is_ascii(name)
}

class Flavour {
    tostring()
}

class StepSource {
    def __init__(self, stepsource)    
}

class FileParamValue {
    file : String
    key : String
    __init__(filepath, key)
    tostring()
}

class Node {
    __init__(name, inputdict, outputdict, stepsource)
}

```

### Scheduler
```mermaid
classDiagram

class Scheduler {
    chef : Chefkoch
    plan : Plan
    workers : list of Worker
    __init__(chef, Plan)
    update() Update current status of scheduler
}


class Worker {
    scheduler : Scheduler
}
Scheduler --> Worker
```
### Container
``` mermaid
classDiagram

class JSONContainer {
    !!! Is Read-Only if filename is specified
    __init__(filename=str, data=dict) Create Container or load JSON from file
    __getitem__() Return element
    __setitem__() Add an element
    save(filename) saves dict to a given name
    hash() computes hash over dict
    __eq__(container) compares two dictionaries
    merge(container) update data with a information from different container
}

class YAMLContainer {
    !!! Is Read-Only
    filename : str
    data : Yaml-Container
    __init__(filename) Read YAML configuration
    __getitem__() Return element or subcontainer
    __hasattr__() Check if YAML contains an item of given name
    save() : None

}
```
### Step
```mermaid
classDiagram

class StepBuiltIn {
    <<abstract class of Step>>
}


class StepResource {
    <<abstract class of Step>>
    resource : Resource
    logger : new logger
    executeStep()
}
StepShell --|> StepResource
StepPython --|> StepResource
StepSubRecipe --|> StepResource

class StepShell {
    <<of Step>>
    script : path to script
    __init__(shelf, depenendencies, logger)
    executeStep()
}

class StepPython {
    <<of Step>>
    module : python-module
    found : boolean
    __init__(shelf, dependencies, logger)
    executeStep()

}

class StepSubRecipe {
    <<of Step>>
}

class StepBuiltInCollect {
    <<of StepBuiltIn>>
}
StepBuiltInCollect --|> StepBuiltIn

class Step {
    <<abstract class of Item>>
    mapping : dependencies
    __init__(shelf, dependencies)
}
StepResource --|> Step
StepBuiltIn --|> Step

```
### Item
```mermaid

classDiagram
class Item {
    <<abstract base class>>
    createHash() hashname
    checkHash() Bool
    check() Bool
}

class Result {
    <<of Item>>
    result: Result
    __init__(fridge, name, ...)
}
Result --|> Item

class TarBall {
    __init__(Resource)
    verify()
    create()
    extract()
}

class Resource {
    <<of Item>>
    shelf : shelf of ressource
    path : path to Ressource
    type : str
    createResourceHash()
    getContent()
}
Resource --|> Item
Resource --> TarBall
```
### Fridge
``` mermaid
classDiagram

class Fridge {
    chef : Chefkoch
    basePath : str
    items : map of Shelf
    __init__(chef, basePath) Fridge
    update() None
    makeDirectory(path) None
    makeResources(Resources(dict), bool)
    makeFlavours(Flavours)
    makeItemShelves(ouputs)
    getItem(name)
    getShelf(name)
}

class Shelf {
    <<abstract base class>>
    fridge : Fridge
    name : str
    items : map (?)
    path : str
    name : str
    __init__(fridge, name)
    __len__()
    __next__()
    __iter__()
}
Shelf "*" --* "1" Fridge

class FlavourShelf {
    <<of Shelf>>
    items : list of object
    ranges(f(dict))
    makeFullList(Flavours)
    printFlavour()
}
FlavourShelf --|> Shelf

class ItemShelf {
    <<of Shelf>>
    <<was: FridgeShelf>>
    name : str
    items : map <hash> of Item
    find()
    addItem(item)
}
ItemShelf --|> Shelf
```
### Helper Functions:
```python
def get_hash_from_file(file):
    '''
    Return the hash of a file handle
    '''

def get_hash_from_filename(filename):
    '''
    Return the hash by filename (calls get_hash_from_file)
    '''
```

# General remarks

# Command-line interface
current options:
1. **chef help** 
    > displays all options currently available
2. **chef test**
    > initializes the chef-instance
    > add "-o 'option=x'" to change the options
# Module API