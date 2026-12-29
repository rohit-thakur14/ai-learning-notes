**Topics**

- Datasets
- Evaluators
    - Code Evaluators
    - LLM-as-Judge
- Experiments
- Evals in CI

## Datasets

A dataset is a collection of test examples. It has an input and optionally an output reference.

**Input** is usually in the same shape that agent takes, 
for ex: 
```json
{"messages":[{"role":"user","content":"What flights are there from SFO to Denver next Friday under $300?"}]}
```
**Reference Output** is whatever the **Evaluator** requires to grade the agent that it can not get from the input or output such as:

- An exact answer to compare against
- A sample good answer for a judge to compare the agent's reply to
- Criteria the output should meet, like "calls a certain tool", "policy ABC is mentioned"

**How to Create a Dataset**

- From the traces
- Write manually
- Export Json/ Synthetic trace(LLM generated)


## Evaluators

An evaluator scores the run of an agent.
A **score** can be:
    - Boolean (pass/fail)
    - a number on a continuous scale
    - categorical labels (for ex: "helpful", "off-topic")

**Types**

- **Human Review** :
    - Manually grades the agent traces
    - Its mainly used to validate and caliberate the result by other two evaluators i.e code and LLM-as-Judge
    - Its for subjective context and most reliable signal.
    - Its slow and expensive

- **Code Evaluator** : 
    - is a function that checks the run deterministically
    - used for validating objective criteria and is fast

- **Model-as-Judge** :
    - Grades the run against defined prompt rubrics
    - is used for grading subjective / context-dependent criteria
    - is slow, costs money and non-deterministic


## Experiment

An experiment runs your agent on every example in a dataset. The experiment records
    - the agent outputs
    - result of the evaluator if configured

A **target** function is called by the experiment(evaluate function) to run the agent with inputs from dataset example

```python
#target function
def run_agent(inputs: dict) -> dict:
    return agent.invoke(inputs)
```

```python
# running an experiment on the dataset DATASET_NAME using # target function run_agent
from langsmith import evaluate
results = evaluate(run_agent, data=DATASET_NAME, experiment="experiment-name", max_concurrency=2)
```





