# coreRL

coreRL is the **core RL environment and training engine** for AI agents.

It provides the shared infrastructure used by both the **startup** and **research** repos to:
- define RL environments
- plug in agents
- plug in algorithms
- run training and evaluation


## Overview

coreRL is responsible for:

- Instantiating RL environments from structured specifications
- Running agents inside those environments
- Training or optimizing agent decision-making policies
- Returning metrics, logs, and trained policies

> coreRL trains the agent’s **decision-making policy**, not the underlying LLM weights (in v1).

---

## Core Design

### 1. Algorithm Plug

coreRL is **algorithm-agnostic**.

- You can plug in your own custom RL algorithm like PPO, Q-learning, custom, etc.
- It does **not assume a specific learning method**
- It provides the **training base and interfaces**, not full algorithm implementations

> coreRL contains the machinery an RL algorithm needs to operate.

---

### 2. Agent Plug

Agents are passed into coreRL via a **standardized interface**.

- Users upload agents in the startup repo. So in coreRL we also make it so you can plug-in your agent. 
- These agents are **wrapped**, not used as raw code
- The adapter exposes a clean interface for:
  - state → action decisions
  - training/optimization hooks

> Uploaded agents represent an **implicit policy** (heuristics, prompts, workflows), not a clean RL policy.

coreRL optimizes a **trainable control layer** around the agent.

---

### 3. Environment Specs Plug

coreRL builds environments from Environment Specifications. So you provide your environment specs and it creates a RL environment based on that. 

- Input: structured environment spec
- Output: runnable RL environment

The spec defines:
- tasks
- tools/actions
- rewards
- constraints (latency, cost, memory, etc.)
- evaluation metrics

coreRL includes logic to:
- validate specs
- fill defaults
- assemble environments from components

#### Environment Generation:
- in the startup repo we get the client agent domain-specific info and we convert that into some environment specification that is passed into the coreRL repo to generate the custom environment, that we can train the agent in. The coreRL repo should have some clever logic for ai agent environment generation given the environment specs.
    - startup repo does the semantic/domain interpretation → produces a structured environment spec with these data → passes spec to the coreRL repo which instantiates the custom runnable environment.
        - understanding an arbitrary client business. inferring goals from vague documents. deciding what success should mean from raw product info.
        - understand the client’s business/use-case.
        - infer candidate goals
        - infer constraints
        - identify tools and decisions
        - define what success/failure should mean
        - identify likely failure modes
        - construct the environment specification


## Training Loop

coreRL runs:

```text
Environment + AgentAdapter + Algorithm → Training → Evaluation