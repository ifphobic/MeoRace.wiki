* [ToDo](ToDo)

## 01_Requirements
* [Use Cases](Use Cases)
* [Task editor](Task editor)

## 02_Specification
* [Screenmap](Screenmap)
* [Page Modules](Page Modules)
* [Module Interface](Module Interface)

## 03_Implementation
* [DB Structure](DB Structure)


# Glossar
* Race = A racing session with start and end time
* Racer =  A somewhat competitive participant in the race
* Station/Customer = Manned, accepts or declines actions or series of actions and tasks
* Dispo = Manned, assigns task to racers (manually or randomly/monopoly-style)
* Task = Collection of actions a racer needs to do, may have time constraints and a value/prize
* Action = A point the racer has to reach and then do something
* Marshal = The host of the race, does set up everything
* Modules = Interchangeable parts of business logic that combines into races of different style
* Result View = The up-to-date public list of racers and their points/value/time
* Task market = The up-to-date public list of possible tasks and their current value (only if market module is used)