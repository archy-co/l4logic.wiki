## elements.py
This module contains implementations of logic elements. The following classes were implemented:
- Connnection 
- Constant
- Variable
- AndGate
- OrGate
- NotGate
- XorGate
- NandGate
- NorGate
- Multiplexer
- Encoder
- Decoder
- FullAdder
- AdderSubtractor
- RightShifter
- SRFlipFlop

---

## scheme.py
In this module class Scheme and related exceptions are implemented. Class Scheme is container for elements,
which are placed there

### Exceptions
* **CycleNotAccepted** 
    This exception is raised in Scheme add\_connection method if currently
    added connection created cycle
* **IdIsAlreadyTakenError**
    This exception is raised in Scheme add\_element method if the id argument
    for this method is already taken by another element in the scheme
* **NoSuchIdError**
    This exception is raised when scheme element is being accessed with non-existent id
* **NoSuchOutputLabelError**
    Indicates that element does not have specified output label
* **NoSuchInputLabelError**
    Indicates that element does not have specified input label
* **InputIsTakenError**
    This exception is raised in Scheme \_validate\_connection method when user tries
    to connect new element to already taken input of the existing element.
    This is not fatal Error, but user may have option to be informed about this
    occasion and may have an opporunity to tackle it.
    Also this exception can be handled without user interference, ignoring this
    exception it in main module
* **WrongElementTypeError**
    This exception is raised when specified element type represented by str does not
    match any class, so it can not be created


### Attributes
* **\_elements** -- dictionary of elements, where key -- element id, value -- object of type BasicElement

### Methods
* **add\_element**
    Validates element\_id and element\_type, then if they are valid,
    adds new element to the scheme at specified position
* **\_validate\_id**
    Checks if the <id> is already assigned to an element in <self.\_elements> (there is
    an element with such id as key in the self.\_elements dictionary)
    Return:  True if id is available
             False if id is already taken
* **add\_connection**
    Add connection from *output\_label* output of element with id *source\_id*
    to *input\_label* input of element with id *destination\_id* if validation
    is successful
    If there is no such output label / input label, corresponding Exception
    will be raised
* **\_validate\_connection**
    Validates connection between two elements: whether destination inputs are
    not taken
* **\_\_getitem\_\_**
    Implements square brackets operator to access element from \_elements with
    id specified in square brackets
* **delete\_element**
    Deletes element from scheme with all conections. Corresponding connections
    of connected elements are set to None
* **delete\_connection**
    Deletes connection between elements by deliting source output and destination
    input
* **run**
    Runs scheme and returns dictionary of outputs
* **\_\_iter\_\_**
    Returns iterator of \_elements dictionary values
* **\_reset**
   Set output value of each element in scheme to default
* **\_\_str\_\_**
    Returns string representation of scheme's state
* **clear**
    Deletes all connections between elements in scheme and then the elements themselves


---
---
---