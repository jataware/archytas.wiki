Welcome to the archytas wiki!


## Built-in Tools
- ask_user
- datetime
- timestamp
- PythonTool

## Demo Tools
- fib_n
- example_tool
- calculator
- Jackpot
- ModelSimulation




## Custom Tools

```python
from archytas.tools import tool

@tool()
def example_tool(arg1:int, arg2:str='', arg3:dict=None) -> int:
    """
    Simple 1 sentence description of the tool

    More detailed description of the tool. This can be multiple lines.
    Explain more what the tool does, and what it is used for.

    Args:
        arg1 (int): Description of the first argument.
        arg2 (str): Description of the second argument. Defaults to ''.
        arg3 (dict): Description of the third argument. Defaults to {}.

    Returns:
        int: Description of the return value

    Examples:
        >>> example_tool(1, 'hello', {'a': 1, 'b': 2})
        3
        >>> example_tool(2, 'world', {'a': 1, 'b': 2})
        4
    """
    return 42
```

## Toolsets and Stateful Tools
(TODO)