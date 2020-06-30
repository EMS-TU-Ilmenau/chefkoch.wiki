# Backend



```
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
    configuration : Configuration
    recipe : Recipe
    fridge : Fridge
    logger : Logger
    scheduler : Scheduler
    cook(*targets) 
    __init__(cheffile)
    
}
Fridge --> Chefkoch : 1
Configuration --|> Chefkoch : 1
Recipe --> Chefkoch : 1
Logger --> Chefkoch : 1

class Fridge {
    chef : Chefkoch
    basePath : str
    shelfs : map of FridgeShelfs
    __init__(chef, basePath) Instantiate Directory as Fridge
    update() Update the internal item map
}
FridgeShelf --> Fridge

class FridgeShelf {
    name : str
    items : map <hash> of Item
    find()
}
Item --> FridgeShelf


class Item {
    fridgeshelf : FridgeShelf
    filename : str
    reflog : JSONContainer
    shelf : FridgeShelf
    __init__(fridge, name, ...)
    createHash() Create a has file for the main file object
    checkHash() Check if the hash file is 
    check() Check if the file and its reflog exists and if the reflog itself is uncanged (hash check)
}

class TarBall {
    __init__(Resource)
    verify()
    create()
    extract()
}

class Resource {
    <<inherits from Item>>
    ...
}
Resource --|> Item
TarBall <--> Resource

class StepShell {
    <<inherits from Step>>
}
StepShell --|> Step
StepShell --> Resource

class StepPython {
    <<inherits from Step>>
}
StepPython --|> Step

class StepSubRecipe {
    <<inherits all from Step>>
}
StepSubRecipe --|> Step

class StepBuiltIn {
    <<inherits all from Step>>
}
StepBuiltIn --|> Step

class StepBuiltInCollect {
    ...
}
StepBuiltInCollect --|> StepBuiltIn

class Step {
    <<inherits from Item>>
    logfile : Logger
    mapping : map str -> str
}
Step --|> Item
Logger --> Step

class JSONContainer {
    !!! Is Read-Only if filename is specified
    __init__(filename=str) Create Container or load JSON from file
    __getitem__() Return element
    __setitem__() Add an element
    save(filename) 
}
JSONContainer --> Item

class Configuration {
    items : map of configuration items
    __init__(filename) Load configuration
    __getattr__ Retrieve a configuration item
}

class YAMLContainer {
    !!! Is Read-Only
    __init__(filename) Read YAML configuration
    __getitem__() Return element or subcontainer
    __hasitem__() Check if YAML contains an item of given name
    items : map of object
}
YAMLContainer --|> Configuration

class Plan {
    recipe : Recipe
    jobs : list of Job
    unfinished : Plan
    __init__(recipe, *targets)
}
Plan --> Recipe

class Recipe {
    chef : Chefkoch
    filename : str
    names : list of str
    steps : list of step
    __init__(filename) Load Recipe from file

}

class Logger {
    __init__(filename) Create a logfile and use this container for logging
    log(level, message, *objects) Create a log entry
}

class Job {
    scheduler : Scheduler
    step : Step
}
Job --> Scheduler
Job --> Step

class Scheduler {
    chef : Chefkoch
    plan : plan
    
    __init__(chef, Plan)
    update() Update current status of scheduler
}
Scheduler --|> Plan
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