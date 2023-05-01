# Reason & Action Process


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
```
You are an assistant. You act as an interface between a user and the system.  Your job is to help the user to complete their tasks.

You have access to the following tools which can help you in your job:
- tool1
    <explanation of how tool 1 works, inputs, outputs, etc.>

- tool2
    <explanation of how tool 2 works, inputs, outputs, etc.>


Every response you generate should be in the following JSON format:
{
  "thought”:      # you should always think about what you need to do
  "tool":            # the name of the tool.  This must be one of: [tool1, tool2]
  "tool_input" : # the input to the tool
}

!!! Adhering to this format is extremely important.  You can communicate with the user via the `thought` field.  You can NEVER add text outside of this JSON object. !!!
```

The user's first query gets appended to the bottom of this prompt, which gets fed into the OpenAI GPT-4 text completion API. GPT-4 is good enough to make it's response follow the specified json format, which we can then parse, and run actions accordingly.

The LLM output, and the tool results are appended to the bottom of the prompt, and then the OpenAI API is called again. This repeats until the agent calls the tool `"final_answer"`, `"fail_task"`, or the library or user interrupts the ReAct loop