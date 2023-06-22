Archytas provides several built-in tools, both for demonstrating how to make tools, and for actual functionality

## System Tools: [tools.py](https://github.com/jataware/archytas/blob/master/archytas/tools.py)
- **ask_user:** lets the LLM ask the user a question, and returns the user's response
- **datetime:** returns the current date+time in UTC
- **timestamp:** returns the current unix epoch time (seconds since midnight Jan 1 1970)
- **PythonTool:** lets the LLM run a python script. see [[Python Interpreter Tool]]

## Demo Tools: [demo_tools.py](https://github.com/jataware/archytas/blob/master/archytas/demo_tools.py)
These are example tools mainly used to demonstrate how to create and format new tools and toolsets
- **fib_n:** computes the n'th fibonacci number
- **example_tool:** simple demonstration of how to format tools correctly
- **calculator:** computes the result of simple calculations given as a string
- **Jackpot:** example of a class based tool. Runs a simple lottery game.
- **ModelSimulation:** example of a class based tool. Runs a simple SIR model simulation.
- **pirate_subquery:** demonstrates running a sub LLM query as part of a tool. Answers the input question with a pirate accent