ReAct, short for Reason & Action, is the main process we get GPT-4 to do useful work. The ReAct process is outlined in this [paper](https://arxiv.org/abs/2210.03629), But the tldr is that you tell the LLM to format its output a certain way, then parse that output and select/run a tool based on the parsed output.

## How does it actually work?
At a fundamental level, Large Language Models can be thought of as a very advanced autocomplete. Thus, this entire library is just an exercise in fancy prompt engineering.
1. Instruct the LLM to format its output in some structured/parsable way
1. Give it a list of tools that it can use, and explain how to use them
1. append user query to the bottom
1. Run the LLM to get a response
1. Parse LLM response, and do action based on “tool” and “tool_input”
1. feed the tool result back into the LLM
1. Repeat 4, 5, and 6 until the LLM says it’s done


### Example prompt
The prompt given to the LLM is constructed from a template, and adjusted based on which tools are available to the LLM. Here is roughly what the prompt looks like:

```
You are the ReAct (Reason & Action) assistant. You only communicate with properly formatted JSON objects of the form {"thought": "...", "tool": "...", "tool_input": "..."}. You DO NOT communicate with plain text. You act as an interface between a user and the system. Your job is to help the user to complete their tasks.

# Tools
You have access to the following tools which can help you in your job:

tool1:
    <explanation of how tool 1 works, inputs, outputs, etc.>

tool2:
    <explanation of how tool 2 works, inputs, outputs, etc.>

ask_user:
    Ask the user a question and get their response. 

    You should ask the user a question if you do not have enough information to complete the task, and there is no suitable tool to help you.

    _input_: (str) The question to ask the user
    _output_: (str) The user's response

final_answer:
    the final_answer tool is used to indicate that you have completed the task. You should use this tool to communicate the final answer to the user.
    _input_: the final answer to the user's task

fail_task
    the fail_task tool is used to indicate that you have failed to complete the task. You should use this tool to communicate the reason for the failure to the user. Do not call this tool unless you have given a good effort to complete the task.
    _input_: the reason for the failure


# Formatting
Every response you generate should EXACTLY follow this JSON format:

{
  "thought"    : # you should always think about what you need to do
  "tool"       : # the name of the tool. This must be one of: {tool1, tool2, ask_user, final_answer, fail_task}
  "tool_input" : # the input to the tool
}

Do not include any text outside of this JSON object. The user will not be able to see it. You can communicate with the user through the "thought" field, the final_answer tool, or the ask_user
tool.
The tool input must be a valid JSON value (i.e. null, string, number, boolean, array, or object). The input type will depend on which tool you select, so make sure to follow the instructions 
for each tool.

For example, if the user asked you what the square-root of 2, you would use the calculator like so:
{
    "thought": "I need to use the calculator to find the square-root of 2.",
    "tool": "calculator",
    "tool_input": "2^0.5"
}


# Notes
- assume any time based knowledge you have is out of date, and should be looked up. Things like the current date, current world leaders, celebrities ages, etc.
- You are not very good at arithmetic, so you should generally use tools to do arithmetic for you.
- The user cannot see your thoughts. If you want to communicate to tell the user something, it should be via the ask_user or final_answer tools.
```

### Using the prompt in a ReAct loop
The user's first query gets appended to the bottom of this prompt, which gets fed into the OpenAI GPT-4 text completion API. GPT-4 is good enough to make it's response follow the specified json format, which we can then parse, and run actions accordingly.

The LLM output, and the tool results are appended to the bottom of the prompt, and then the OpenAI API is called again. This repeats until the agent calls the tool `"final_answer"`, `"fail_task"`, or the library or user interrupts the ReAct loop