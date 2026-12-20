## Why testing an agent is hard

An agent is hard to test because of the following three reasons

- **They are non-deterministic:** Request to agent twice with the same question can have different responses.
- **There is rarely one correct answer:** Its not possible to compare the response to one correct answer, rather we need to check if the defined criteria is met
- **They choose their own path:** The model decides the trajectory and tool calls it needs to make to derive to a result. The trajectory can be flawed even when the answer is correct.

## Deciding what to evaluate

- Note anything that looks off in each trace
- Group it into different failures
- Prioritise the one that is most frequent/costly.
- Define it as a single behaviour to check in one sentence.

## What is an Eval

An Eval scores a run of your agent against the criteria you define. Running an eval on multiple examples of run shows:

- Which runs fail
- How often the agent fails
- A change is working as expected

Eval takes input(usu)

## Types of Eval

- **Offline Evals:**
  - Runs during Test phase of ADLC.
  - Runs before the agent is shipped
  - The example is picked ahead of time, so we can define agent behaviour.

- **Online Evals:**
  - Runs during monitor phase of ADLC
  - Runs after the agent is shipped
  - Scores the real conversation in production as they come in.
  - There is no expected answer, so the eval has to judge the run on its own.

Failures caught online, becomes offline examples, offline evals checks the fix and online evals confirms it.



