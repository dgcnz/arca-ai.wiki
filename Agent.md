The `Agent` class serves to englobe, centralize and simplify inter-component communication to ensure its validity. It also provides a comprehensive and unified interface that Observers can use to query and interact with the Agent's components and that Developers can use to easily set up a component network for their AI.

## Attributes


`name (str)`: name of the agent
`actuators (Dict[str, Actuator])`: collection of Actuators
`sensors (Dict[str, Sensor])`: collection of Sensors
`interpreters (Dict[str, Intepreter])`: collection of Interpreters
`models (Dict[str, Model])`: collection of Models
`observers (List[Observer])`: collection of Observers (DP)
`history (NestedDefaultDict)`: Stores messages from source Component to destination Component in structure `src.category/src.name/dest.category/dest.name`.


`def __init__(self, name: str):`

`def shutdown(self) -> None:`

`def add_component(self, e: Component) -> None:`

`def attach_observer(self, observer: Observer) -> None:`

`def detach_observer(self, observer: Observer) -> None:`

`def notify_observers(self, keyword: str) -> None:`

`def sendID(self,
           msg: Union[Information, str],
           rcv: Optional[Component] = None) -> None:`
    
    Callback function that is executed in an Component to pass a msg (can be Information or just a string) to another Component.

    Args:
        msg (Union[Information, str]): message can be a Percept, Interpretation, Action or string.
        rcv (Optional[Component]): receiver might be optional, since Information already contains such data.

    Returns:
        None
    

`def associate(self, src: Component, dest: Component) -> None:`


def dump_history(self):
