## Deep Agents

### What is an Agent?
    An agent is a model calling tools in a loop until it completes a task and returns a result

### What is a Harness?
    A harness is everything that connects the model to the real world, everything around the model that helps it complete its tasks.

**Made up of**
   
    - Skills
    - Memory
    - Tools
    - Subagents
    - Human In the Loop
    - Context
    - Base system prompt
 
**Job of a Harness**
    
    To give model right context at the right time

**Why you need a Harness?**
    
    - take action 
    - connect to a specific data
    - Manage contexts to avoid context overflow.
    - Human approval for sensitive tasks
    - parallelise tasks 
    - Improve over time


### What is Deep Agents?
    Deep Agents is a purpose built customizable agent harness.

**Capability**

```mermaid
flowchart TD
    DA[Deep Agent<br/>Purpose-built customizable harness]

    DA --> EE[Execution Environment]
    EE --> FS[Filesystem]
    EE --> SB[Sandbox]
    EE --> IN[Interpreter]

    DA --> CM[Context Management]
    CM --> SK[Skills]
    CM --> ME[Memory]
    CM --> SU[Summarization]
    CM --> CO[Context Offloading]
    CM --> PC[Prompt Caching]

    DA --> DE[Delegation]
    DE --> PL[Planning]
    DE --> SA[Subagents]

    DA --> ST[Steering]
    ST --> HITL[Human in the Loop]
```
