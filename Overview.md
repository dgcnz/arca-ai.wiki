## The big picture

![The path of Information](https://github.com/dgcnz/arca-ai/tree/master/docs/figures/infopath.png)

## Agent
The `Agent` class serves to englobe, centralize and simplify inter-component communication to ensure its validity. It also provides a comprehensive and unified interface that Observers can use to query and interact with Agent's components and Developers can use to easily set up a component network for their AI.

## Information

An abstract class that serves as a union of the `Percept`, `Interpretation` and `Action` classes.

## Entity

An `Entity` is a class that defines the general behavior of Sensors, Interpreters, Models and Actuators. It implements two simple methods (`add_destination_ID()` and `dumpID()`), defines an abstract function `dump_history()` and "declares" three variables (`name`, `destinations_ID`, `sendID`). 

**Entities**
* [Sensor](https://github.com/dgcnz/arca-ai/wiki/Sensor)
* [Interpreter](https://github.com/dgcnz/arca-ai/wiki/Interpreter)
* [Model](https://github.com/dgcnz/arca-ai/wiki/Model)
* [Actuator](https://github.com/dgcnz/arca-ai/wiki/Actuator)