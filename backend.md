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
    basePath : str
    fridge : Fridge
    recipe : Recipe
    plan : Plan
    configuration : Configuration
    logger : Logger
    scheduler : Scheduler
    cook(*targets) 
    __init__(cheffile)
    
}
Fridge --> Chefkoch
Recipe --> Chefkoch
Plan --> Chefkoch
Scheduler --> Chefkoch
Logger --> Chefkoch
Configuration --> Chefkoch

class Fridge {
    chef : Chefkoch
    basePath : str
<<<<<<< Updated upstream
    shelfs : map of FridgeShelfs
=======
    items : map of Shelf
>>>>>>> Stashed changes
    __init__(chef, basePath) Instantiate Directory as Fridge
    update() Update the internal item map
}
Shelf --> Fridge : map

class Shelf {
    <<abstract base class>>
    fridge : Fridge
    name : str
    items : map (?)
}
ItemShelf --|> Shelf

class FlavourShelf {
    <<of Shelf>>
    items : list of Flavour
}
FlavourShelf --|> Shelf

class Flavour {
    ...
}
Flavour --> FlavourShelf : list

class ItemShelf {
    <<of Shelf>>
    <<was: FridgeShelf>>
    name : str
    items : map <hash> of Item
    find()
}
Item --> ItemShelf : map


class Item {
<<<<<<< Updated upstream
    fridgeshelf : FridgeShelf
=======
    <<abstract base class>>
    createHash() Create a has file for the main file object
    checkHash() Check if the hash file is 
    check() Check if the file and its reflog exists and if the reflog itself is uncanged (hash check)
}
Resource --|> Item
Step --|> Item
Result --|> Item

class Result {
    <<of Item>>
    shelf : Shelf
>>>>>>> Stashed changes
    filename : str
    scheduler : Scheduler
    reflog : JSONContainer
    step : Step
    shelf : FridgeShelf
    __init__(fridge, name, ...)
}
JSONContainer --> Result
Logger --> Result

class TarBall {
    __init__(Resource)
    verify()
    create()
    extract()
}

class Resource {
    <<of Item>>
    ...
}
TarBall <--> Resource

class StepShell {
    <<of Step>>
}
StepShell --|> Step
StepShell --> Resource

class StepPython {
    <<of Step>>
}
StepPython --|> Step

class StepSubRecipe {
    <<of Step>>
}
StepSubRecipe --|> Step

class StepBuiltIn {
    <<abstract class of Step>>
}
StepBuiltIn --|> Step

class StepBuiltInCollect {
    <<of StepBuiltIn>>
}
StepBuiltInCollect --|> StepBuiltIn

class Step {
    <<abstract class of Item>>
    logfile : Logger
    mapping : map str -> str
}
Result --> Step

class JSONContainer {
    !!! Is Read-Only if filename is specified
    __init__(filename=str) Create Container or load JSON from file
    __getitem__() Return element
    __setitem__() Add an element
    save(filename) 
}

class Configuration {
    <<of YAMLContainer>>
    items : map of configuration items
    __init__(filename) Load configuration
    __getattr__ Retrieve a configuration item
}

class YAMLContainer {
    !!! Is Read-Only
    filename : str
    __init__(filename) Read YAML configuration
    __getitem__() Return element or subcontainer
    __hasitem__() Check if YAML contains an item of given name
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
    steps : list of step
    __init__(filename) Load Recipe from file
}
Plan --> Recipe

class Logger {
    __init__(filename) Create a logfile and use this container for logging
    log(level, message, *objects) Create a log entry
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

# Module API