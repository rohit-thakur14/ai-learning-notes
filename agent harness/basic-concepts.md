## Concepts

Basic Concepts include 
 - creating a deep agent
 - adding system prompt 
 - tool calls
 - MCP
 - Messages, threads and checkpointers
 - Human In the Loop(HITl)


### Create a deep agent

You can create a deep agent using create_deep_agent module. this does the heavy lifting by creating agent loop etc. 

Simple code is as follows

```python
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent
model = init_chat_model("openai:gpt-4o-mini", timeout=60, max_retries=2) 
agent = create_deep_agent(model=model)
response = agent.invoke({"messages":[{"role":"user","content":"what is an LLM?"}]})
print(response['messages'][-1].text)
```

### System Prompt

System prompt are instructions that guides model and is part of every call. Its re-sent on every turn ahead of the conversation.

use system_prompt argument to pass your own instructions

```python
from langchain.chat_models import init_chat_model
from deepagents import create_deep_agent
model = init_chat_model("openai:gpt-4o-mini", timeout=60, max_retries=2)

SYSTEM_PROMPT = """ You are a langchain agent engineer. 
                Your task is to help answer any questions with example relevant to langchain, langgraph and deepagents. Any questions asked outside this domain, you should respond with "Sorry, I am specialised only to answer questions related with Langchain"
                """
agent = create_deep_agent(
    model=model,
    system_prompt=SYSTEM_PROMPT
)
response = agent.invoke({"messages":[{"role":"user","content":"What are the main capabilities of deep agents?"}]})
print(response['messages'][-1].text)

```
**prompt caching** is a technique where the model caches the longest prefix(such as system_prompt, tool schemas etc) and reuses it in the next turn.
**Cache breakpoint** is a marker placed at a specific point that tells model to cache everything up to here.


### Tools 

Tools are functions you give an agent so it can act:look things up, call APIs, run queries, write files etc.

**Built in tools**: 
- ls, read_file, write_file, edit_file, delete
- glob, grep
- execute (run shell commands)
- task (delegate work to subagents)

A write_todos an opt-in running todo list tool is also available through TodoListMiddleware

Anatomy of @tool
```python
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool

@tool # registers function as a langchain tool
def square_of_num(num: float) -> float:
    """ Calculates square of a number """ 
    return num ** 2
```
function name, schema and description is passed to the model so that it can decide when to use which tool with the right argument.
A model outputs AIMessage with tool_calls **list** which the agent runtime intercepts and directs to Tools which then executes the requested tool and returns the response back to the model using ToolMessage via a tool_call_id.

Sample agent code:

```python
from deepagents import create_deep_agent
from langchain_core.tools import tool
from langchain.chat_models import init_chat_model

SYSTEM_PROMPT = """
   You are a Mathematician. Given a number you can calculate square and square root of a number.
   Use tools square_of_num and square_root respectively. Any questions asked other than this, please respond with its not in your scope
   """

@tool
def square_of_num(num: float) -> float:
    """ calculates square of a number"""
    return num ** 2

@tool
def square_root(num: float) -> float:
    """calculates square root of a number"""
    return num ** 0.5

model = init_chat_model("openai:gpt-4o-mini", timeout=60, max_retries=2)

agent = create_deep_agent(model=model,
system_prompt=SYSTEM_PROMPT,
tools=[square_of_num, square_root]
)

response = agent.invoke({"messages":[{"role":"user", "content":"calculate square and square root of 234?"}]})
print(response["messages"][-1].content)

```
