# Custom variables
Use _variables_ parameter with a dictionary of scalar to add custom variables accessible with "$var.variable_name" syntax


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
    "color": "$var.color",
    "size": {
        "width": "$var.width",
        "length": "$var.length"
    }
}

# custom variables
variables = {
    "color": "red",
    "width": 10,
    "length": 20
}

# control and setup
configuration = control_and_setup(configuration, controls, variables, to_object=True)

# display values
# will display the custom variables
print(f"Name: {configuration.name}")
print(f"Color: {configuration.color}")
print(f"Size: {configuration.size.width}x{configuration.size.length}")
```

_Output of the script_
``` ini
Name: Ford ka+
Color: red
Size: 10x20
```