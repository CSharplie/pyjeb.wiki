# setup_and_control function

The function __control_and_setup__ is the only one to use in PyJeb. It use to apply controls and setup default and variables values.

__Definition:__ control_and_setup(\<configuration>,
    <[controls](controls-configuration)>,
    \[<[variables](custom-variables)>],
    \[<[functions](custom-functions)>],
    \[<to_object>])

__Parameters:__
| Name          | Mandatory | Type | Description |
|---------------|:---------:|:----:|:------------|
| configuration |    yes    | Dict | A dictionary (of scalar or array or dictonnary) who contain the configuration to control and variabilize
| controls      |    yes    | List | A list of dictionnaries who define the structure of configuration. See all about the structure in [controls page](/docs/config/controls.md)
| variables     |     no    | Dict | Custom variables accessible by configuration. See all about it in [custom variable page](/docs/variables/custom.md)
| functions     |     no    | Dict | Custom parametrized variables accessible by configuration. See all about it in [custom variable page](/docs/variables/custom.md)
| to_object     |     no    | Bool | Transform the output into an object. If false the output keeps dictionary format (default: false)

__Return:__ 

Configuration controlled and setup with variables instantiated and functions evaluated.

## Examples
### Simple controls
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
    "color": "black",
    "size": {
        "width": 10,
        "length": 20
    }
}

# control and setup
# will raise an exception because the color is not in the valid_set
configuration = control_and_setup(configuration, controls, to_object=True)
```

### Custom variables
See [Custom variables](custom-variables) for more details and examples.

### Custom functions
See [Custom functions](custom-functions) for more details and examples.
