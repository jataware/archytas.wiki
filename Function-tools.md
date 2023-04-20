# Creating a function tool

Function tools are the simplest way to build custom tools for a `ReActAgent`
1. create your function
1. add type annotations
1. add a docstring (with matching type information)
1. add the `@tool()` decorator

```python
from archytas.tool_utils import tool

@tool()
def myTool(a:int, b:str, c:bool, d:dict|None=None) -> dict:
    """
    Simple description of what myTool does

    Optional more detailed description of how it works

    Args:
    
    """
```


Notes:
- functions can have zero or more arguments so long as they are all valid python equivalents of json object types:
    - `int`, `float`, `str`, `list`, `dict`, `None`