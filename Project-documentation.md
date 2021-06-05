## elements.py
This module contains implementations of logic elements. The following classes were implemented:

### Connnection 
Represents the connection between the output of some element and the input of another element.
##### Attributes:
* `source: BasicElement` - the logic element from which binary output is taken
* `output_label: str` - the name of the output of the source element (it can have several outputs)
* `destination: BasicElement` - the logic element, to which the signal is passed
* `input_label: str` - the name of the input of the destination element (it can have several inputs)

### BasicElement 
An abstract class for defining the interface of the logic elements.
The logic element:
- has inputs with associated labels
- each input is associated with zero or one connection (see class Connection)
- has outputs with associated labels
- each output can be associated with any number of connections (see class Connection).
##### Attributes:
* `value: dict` - a dictionary (each key is a name of the output of the logic element, each value is a boolean) that represents the output of the logic element.
* `position: tuple` - Cell that element posses on separated square. First cell has position (1, 1)
* `_outs: dict` - outputs of the element
* `_ins: dict` - inputs of the element
* `_element_type: str` - string representation of the logic element
* `_id: int` - id of the element
##### Methods:
* `set_input_connection(self, connection: Connection)` - Associate the passed in connection with the specified input
* `delete_input_connection(self, input_label: str)` - Delete the connection associated with the specified input
* `set_output_connection(self, connection: Connection)` - Add passed in connection to the connections associated with the specified output
* `delete_output_connection(self, output_label: str)` - Clear all the output connections
* `check_added_connection(self, compare_id: str, first_call: bool = False)` - Return True if connection doesn't create a cycle. Otherwise, return False. 
  first_call: if element from the connection call this method
  
### BasicLogicGate(BasicElement) 
An abstract class for basic logic gates (such as AND, OR, XOR, NAND, NOR).
    AndGate, OrGate, XorGate, NandGate and NorGate classes inherit from this class.
    This class provides multi-input variants of the elements mentioned above.
##### Attributes:
* `value: dict` - a dictionary (each key is a name of the output of the logic element, each value is a boolean) that represents the output of the logic element.
* `position: tuple` - Cell that element posses on separated square. First cell has position (1, 1)
* `_outs: dict` - outputs of the element
* `_ins: dict` - inputs of the element
* `_element_type: str` - string representation of the logic element
* `_id: int` - id of the element
##### Methods:
* `_logic_of_element(self, *inputs)` - behaviour of logic element. This method must be implemented in subclasses.  
* `_iterate_over_input_values(self)` - return iterator of input values
* `value(self)` - return output value of logic element

### AndGate(BasicLogicGate)
AND logic gate with multiple inputs and one output.
##### Attributes:
* `_element_type: str = AND` - string representation of the logic element
##### Methods:
* `_logic_of_element(self, *inputs)` - calculate and return value of logic AND element

### OrGate(BasicLogicGate)
OR logic gate with multiple inputs and one output.
##### Attributes:
* `_element_type: str = OR` - string representation of the logic element
##### Methods:
* `_logic_of_element(self, *inputs)` - calculate and return value of logic OR element

### XorGate(BasicLogicGate)
XOR logic gate with multiple inputs and one output.
##### Attributes:
* `_element_type: str = XOR` - string representation of the logic element
##### Methods:
* `_logic_of_element(self, *inputs)` - calculate and return value of logic XOR element

### NandGate(BasicLogicGate)
NAND logic gate with multiple inputs and one output.
##### Attributes:
* `_element_type: str = NAND` - string representation of the logic element
##### Methods:
* `_logic_of_element(self, *inputs)` - calculate and return value of logic NAND element

### NorGate(BasicLogicGate)
NOR logic gate with multiple inputs and one output.
##### Attributes:
* `_element_type: str = NOT` - string representation of the logic element
##### Methods:
* `_logic_of_element(self, *inputs)` - calculate and return value of logic NOR element

### NotGate(BasicElement)
NOT logic gate with one input and one output.
##### Attributes:
* `_outs: dict` - outputs of the element
* `_ins: dict` - inputs of the element
* `_element_type: str = NOT` - string representation of the logic element
##### Methods:
* `value(self)` - return output value of logic element

### Constant(BasicElement)
Constant source of signal.
##### Attributes:
* `_constant_value: bool` - output value of the element
* `_element_type: str = CONSTANT` - string representation of the logic element
##### Methods:
* `value(self)` - return output value of logic element

### Variable(BasicElement)
Variable source of signal. 
##### Attributes:
* `_variable_value: bool` - output value of the element
* `_element_type: str = VARIABLE` - string representation of the logic element
##### Methods:
* `value(self)` - return output value of logic element
* `switch(self)` - switch _variable_value to the opposite value

### Multiplexer(BasicElement)
A class for multiplexer element.
    A multiplexer has n select lines and 2**n input lines. The select lines decide signal from
    which input line to send to the output.
##### Attributes:
* `_num_select_lines: int` - 
* `_element_type: MULTIPLEXER` - string representation of the logic element
##### Methods:
* `number_select_lines(self)` - return _num_select_lines
* `value(self)` - return output value of logic element

## visualize.py
This module visualizes the object of Scheme class.

### Visualizer
Visualize scheme elements with schemdraw library.

#### Attributes:
* `__init__(scheme: Scheme, default_label_size: float, max_width: int, max_height: int)`. Creates new instance of this class with specified attributes.
* `get_tkinter_image(iterate_circuit: bool)`. Return tkinter image for current scheme state. iterate_circuit: specifies if to calculate output for image and iterate circuit.

## main.py
This module contains GUI realization and combines all other modules.

### SchemeGUI
Encapsulates tkinter widgets and events bound functions.

#### Methods:
* `__init__(master: tkinter.Tk)`. Creates new instance. `master` is main window of app.
* `start_scheme()`. Starts updating of scheme state and its visualization.
* `stop_scheme()`. Stop scheme updating.
* `update_scheme()`. Update scheme once.
* `redraw_scheme(iterate_circuit: bool)`. Redraw scheme visualization once. `iterate_circuit: bool` specifies if to run scheme.
* `execute_scheme_command(command: str)`. Executes user command.
* `execute_many_commands(commands: list)`. Executes list of commands.
* `write_to_log(info: str)`. Writes `info` to log output field.
* `load_from_file()`. Load commands from file path specified in user entry field.
* `close_app()`. Close application.

## scheme.py
In this module class `Scheme` and related exceptions are implemented. Class `Scheme` is container for elements, which are placed there

#### Exceptions
* `CycleNotAccepted`. 
    This exception is raised in Scheme add\_connection method if currently
    added connection created cycle
* `IdIsAlreadyTakenError`.
    This exception is raised in Scheme add\_element method if the id argument
    for this method is already taken by another element in the scheme
* `NoSuchIdError`.
    This exception is raised when scheme element is being accessed with non-existent id
* `NoSuchOutputLabelError`.
    Indicates that element does not have specified output label
* `NoSuchInputLabelError`.
    Indicates that element does not have specified input label
* `InputIsTakenError`.
    This exception is raised in Scheme \_validate\_connection method when user tries
    to connect new element to already taken input of the existing element.
    This is not fatal Error, but user may have option to be informed about this
    occasion and may have an opporunity to tackle it.
    Also this exception can be handled without user interference, ignoring this
    exception it in main module
* `WrongElementTypeError`.
    This exception is raised when specified element type represented by str does not
    match any class, so it can not be created

### Scheme

#### Attributes
* `_elements: dict`. Dictionary of elements, where key -- element id, value -- object of type BasicElement

#### Methods
* `add_element(element_type: str, element_id: str, position: Tuple[int, int], **kwargs)`.
    Validates element_id and element_type, then if they are valid,
    adds new element to the scheme at specified position
* `_validate_id(id_: str)`.
    Checks if the <id> is already assigned to an element in `self._elements` (there is
    an element with such id as key in the `self._elements` dictionary).
    Return:  True if id is available
             False if id is already taken
* `add_connection(source_id, output_label, destination_id, input_label)`.
    Add connection from `output_label` output of element with id `source_id`
    to `input_label` input of element with id `destination_id` if validation
    is successful
    If there is no such **output label** / **input label**, corresponding Exception
    will be raised
* `_validate_connection(connection: elements.Connection) -> bool`.
    Validates connection between two elements: whether destination inputs are
    not taken
* `__getitem__(key: str)`.
    Implements square brackets operator to access element from _elements with
    id specified in square brackets
* `delete_element(element_id: str)`.
    Deletes element from scheme with all conections. Corresponding connections
    of connected elements are set to None
* `delete_connection(source_id: str, output_label: str, destination_id: str, input_label: str)`.
    Deletes connection between elements by deliting source output and destination
    input
* `run()`.
    Runs scheme and returns dictionary of outputs
* `__iter__()`.
    Returns iterator of **_elements** dictionary values
* `_reset()`.
   Set output value of each element in scheme to default
* `move(element_id, new_position)`.
    Moves element with element_id to new_position
* `__str__()`.
    Returns string representation of scheme's state
* `clear()`.
    Deletes all connections between elements in scheme and then the elements themselves
