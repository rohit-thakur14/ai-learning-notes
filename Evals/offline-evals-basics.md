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
