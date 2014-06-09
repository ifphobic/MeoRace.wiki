* [0 ToDo](ToDo)

## 1 Requirements
* [1 Use Cases](Use Cases)
* [1 Task editor](Task editor)

## 2 Specification
* [2 Screenmap](Screenmap)
* [2 Page Modules](Page Modules)
* [2 Module Interface](Module Interface)

## 3 Implementation
* [3 DB Structure](DB Structure)


# Glossar
* Race = A racing session with start and end time
* Racer =  A somewhat competitive participant in the race
* Station/Customer = Manned or not, where racers conduct the possible actions, not necessary with race-login and access
* Checkpoint = Station where racers can get accepts or declines of previous actions (possibly from other stations without access)
* Dispo = Special station which assigns task to racers (manually or randomly/monopoly-style), further actions like pickup or drop not necessary
* Task = Collection of actions a racer needs to do, may have time constraints and a value/prize
* Action = A point the racer has to reach and then do something
* Marshal = The host of the race, does set up everything
* Modules = Interchangeable parts of business logic that combines into races of different style
* Result View = The up-to-date public list of racers and their points/value/time
* Task market = The up-to-date public list of possible tasks and their current value (only if market module is used)