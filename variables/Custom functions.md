# Custom functions
Use _functions_ parameter with a dictionary of function to add custom parametrized variables accessible with "$func.variable_name('\<parameter>')" syntax.

_:warning: custom functions are evaluated on control_and_setup call_

_:warning: custom functions can allow only one parameter_

_Exemple:_
``` python
import yaml
from pyjeb import control_and_setup

# setup control
controls = [
    { "name": "name" },
    { "name": "color", "valid_set": ["red", "green", "blue"] },
    { "name": "size.width", "type": "int" },
    { "name": "size.length", "type": "int" }
]

# configuration
configuration = {
    "name": "Ford ka+",
    "color": "func.lowercase('RED')",
    "size": {
        "width": 120,
        "length": 200
    }
}

# setup custom function
custom_functions = {
    "lowercase": lambda x: x.lower() # from lambda
}

# control and setup
configuration = control_and_setup(configuration, controls, functions=custom_functions, to_object=True)

# display values
# will display the evaluated function value
print(f"Name: {configuration.name}")
print(f"Color: {configuration.color}")
print(f"Size: {configuration.size.width}x{configuration.size.length}")
```

_Output of the script_
``` ini
Name: Ford ka+
Color: red
Size: 120x200
```