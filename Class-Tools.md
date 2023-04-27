### Toolsets and Stateful Tools
It's straightforward to create sets of related tools, and stateful tools by using the provided @toolset decorator on a class


```python
from archytas.tool_utils import toolset, tool

@toolset()
class ...
```