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
* `position: tuple` - cell that element posses on separated square. First cell has position (1, 1)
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
* `position: tuple` - cell that element posses on separated square. First cell has position (1, 1)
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
- input:
    - sel1
    - sel2
    - ...
    - sel{num_select_lines}
    - in1
    - in2
    - ...
    - in{2**num_select_lines}
- output:
    - out
##### Attributes:
* `_num_select_lines: int` - ...
* `_element_type: MULTIPLEXER` - string representation of the logic element
##### Methods:
* `_get_number_of_selected_line(self)` - count number of select lines
* `number_select_lines(self)` - return _num_select_lines
* `value(self)` - return output value of logic element

### Encoder(BasicElement)
A class for encoder element.
    An encoder knows the number of the high input line, and outputs this number represented by n output lines.
    If several input lines are high, this implementation of encoder takes into account the first one that is high.
    If none of input lines are high, then the all the output lines are low.
    The interface of the encoder element is the following:
- input:
    - input line 1
    - input line 2
    - ...
    - input line {2**num_output_lines}
- output:
    - output line 1
    - output line 2
    - ...
    - output line {num_output_lines}
##### Attributes:
* `_num_output_lines: int` - ...
* `_element_type: ENCODER` - string representation of the logic element
##### Methods:
* `_input_lines_to_number(self)` - ...
* `value(self)` - return output value of logic element
* `number_output_lines(self)` - ...

### Decoder(BasicElement)
A class for decoder element.
    A decoder reads the number represented by n input lines and based on that turns on
    one of 2**n output lines.
    The interface of the encoder element is the following: 
- input:
    - input line 1
    - input line 2
    - ...
    - input line {num_input_lines}
- output:
    - output line 1
    - output line 2
    - ...
    - output line {2**num_input_lines}
##### Attributes:
* `_num_input_lines: int` - ...
* `_element_type: DECODER` - string representation of the logic element
##### Methods:
* `_input_lines_to_number(self)` - ...
* `number_input_lines(self)` - ...
* `value(self)` - return output value of logic element

### FullAdder(BasicElement)
A class for full adder element.
    A full adder element calculates the sum of three bits (2 summands and 1 carry) and outputs the
    sum and the resulting carry.
    The interface of the full adder element is the following:
- input:
    - A
    - B
    - Cin
- output:
    - S
    - Cout
##### Attributes:
* `_element_type: FULLADDER` - string representation of the logic element
##### Methods:
* `value(self)` - return output value of logic element

### AdderSubtractor(BasicElement)
A class for adder-subtractor element.
    An adder-subtractor element calculates the sum or the difference (based on the state of 'sub')
    of two n-digit numbers.
    The interface of an adder-subtractor element is the following:
- input:
    - A0
    - A1
    - ...
    - A{num_bits-1}
    - B0
    - B1
    - ...
    - B{num_bits-1}
    - sub
- output:
    - S0
    - S1
    - ...
    - S{num_bits-1}
    - Cout
##### Attributes:
* `_num_bits: int` - 
* `_element_type: ADDERSUBTRACTOR` - string representation of the logic element
##### Methods:
* `_get_number(self, base, invert=False)` - ...
* `number_bits(self)` - return number of bits
* `value(self)` - return output value of logic element

### RightShifter(BasicElement)
A class for right shifter element.
    A right shifter element shifts bits by some number of bits that depends on which shift line is high.
    In cases when several or zero shift lines are high, the element behaves according to the scheme it implements.
    The following scheme is implemented in this class: images/schemes/right_shifter.png
    Note that it is reasonable to use this element with a decoder.
    The interface of a right shifter element is the following:
- input:
    - in0
    - in1
    - ...
    - in{num_bits-1}
    - shift_line0
    - shift_line1
    - ...
    - shift_line{num_bits-1}
- output:
    - out0
    - out1
    - ...
    - out{num_bits-1}
##### Attributes:
* `_num_bits: int` - 
* `_element_type: SHIFTER` - string representation of the logic element
##### Methods:
* `_read_input(self, base: str)` - read input
* `number_bits(self)` - return number of bits
* `value(self)` - return output value of logic element

### GatedSRFlipFlop(BasicElement)
A class for Gated SR (set - reset) flip-flop element.
    A Gated SR flip-flop can store a single bit.
    It can be either turned on or turned off.
    If it's turned on then it acts like regular SR latch
    It it's turned off then is doesn't react to any change of R and S and return saved output state
    The truth table of this element is the following:
- E = 1
    - S = 0, R = 0 -> Q (initial or previous state)
    - S = 1, R = 0 -> 1
    - S = 0, R = 1 -> 0
    - S = 1, R = 1 -> Forbidden SR latch state
- E = 0
    Return Q regardless of S and R states
- input:
    - S
    - R
    - E
- output:
    - Q
##### Attributes:
* `enable_state: bool = True` - if True, flip flop reacts to input signal. Otherwise, it doesn't change its output value
* `_q: bool = False` - output value
* `_element_type: SR_FLIPFLOP` - string representation of the logic element
##### Methods:
* `_logic(self, base: str)` - calculate and return value of logic AND element
* `switch_enable_state(self)` - switch enable_state to the opposite value
* `value(self)` - return output value of logic element

### GatedDFlipFlop(BasicElement)
A class for gated D (data) flip-flop element.
    A gated D flip-flop can store a single bit.
    It behaves exactly as gated SR flip flop but has 2 inputs instead of 3 and it always behaves predictably
    The truth table of this element is the following:
- E = 1
    - D = Q -> Q
- E = 0
    - Return Q regardless of D state
- input:
    D
    E
- output:
    Q
##### Attributes:
* `enable_state: bool = True` - if True, flip flop reacts to input signal. Otherwise, it doesn't change its output value
* `_q: bool = False` - output value
* `_element_type: SR_FLIPFLOP` - string representation of the logic element
##### Methods:
* `_logic(self, base: str)` - calculate and return value of logic AND element
* `switch_enable_state(self)` - switch enable_state to the opposite value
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
Implements Scheme class and related exceptions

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

