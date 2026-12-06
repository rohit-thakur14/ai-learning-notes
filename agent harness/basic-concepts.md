## Concepts

Basic Concepts include 
 - creating a deep agent
 - adding system prompt 
 - tool calls
 - Messages, threads and checkpointers
 - Human In the Loop(HITl)


### Create a deep agent

You can create a deep agent using create_deep_agent module. this does the heavy lifting by creating agent loop etc. 

Simple code is as follows

```python
from deepagents import create_deep_agent
model = model_name 
agent = create_deep_agent(model=model)
response = agent.invoke({"messages":[{"role":"user","content":"what is an LLM?"}]})
print(response['messages'][-1].text)
```

### System Prompt

System prompt are instructions that guides model and is part of every call. Its re-sent on every turn ahead of the conversation.

use system_prompt argument to pass your own instructions

```python
from deepagents import create_deep_agent
model = model_name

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

