## GenAi 
- class of ai model that can generate new content like, text , img , audiom, code that resemble human-created data
- Example : Sore2 , Nano banana , ChatGpt , Codelamma , Elevenlabs , claude code

### GenAI vs Traditional AI
1) Traditional AI
- find patterns and giving prediction (Spam detection)
- solves problems like regression, classification, clusturing

2) GenAi
- try to learn distribution of data so it can generate new sample out of this
- best part, it mimic humans very well

### Application area
- creative and buisness writing (like in Gmail)
- software Devlopment ( generation , debugging)
- Customer Support
- Education (online education specially) : Doubt , personlised learning 
- Designing : graphics designers, thumbnails, Ads using Sora2 tools
- Used across industry, and it is constanly evolving and improving

### Limtation of tradition genai 
- can only generate not perform task
- has intelligence and reasoning but can't perform actions
- it is reactive not proactive
- doesn't have memory
- Generic text generation
- techniques like RAG can be used to slove some problems

### How Agentic AI can Solve these
- has tools so it can perform action also
- now it is proactive
- can use intelliently tools 
- have contextual memory
- Is adpative
- A subset of GenAI

## Agentic AI
Example : an autonomous agent to hire a person in tech

### Key Characteristic
1) autonomous
- ability to make decisions and make action without needed, step-by-step human instruction.
- it is proactive
- autonomy in multifaceted ways
a) Execution
b) Decision making
c) Tool Usages

#### Autonomy can be controlled by
- permission : limit what tools or action the agent can perform .
- Human in Loop: Insert checkpoint for human approvals
- override control: Allow users to stop, pause or change behaviours
- Guardrails/Policies : define hard rules and ethical boundaries 

2) Goal oriented
- ai operate with persistent objective
- acts as compass for autonomy
- goals comes with constraints
- Goals are stored in core memory
- Goals can be altered

3) Planning
- agent ability to breakdown high level goals into structure sequence of action or subgoals

#### step 1 :
- generate multiple candidate plans
#### step 2 :
- Evaluate each plan
    - efficiency
    - Tools availability
    - Cost
    - Risk
    - Alignment
#### step 3 :
- select the best plan with help of 
    - Human in Loop
    - A pre- programmed policy

4) Reasoning
- cognitive ability for info interpretation, draw conclusion and make decisions, whole in planning and execution

#### Reasoning in Planning
- Goal decomposition
- Tool selection
- Resource estimation: Estimation of time, dependencies, risk

#### Reasoning in Execution
- DM making
- HITL handling: when to pause when to aks for help
- Error Handling: to handle failure

5) Adaptability
- ability to modify the plans, strategies and action in response to unexpected condition
- like in:
    - Failure(in APIs)
    - External feedback(Less no of application)
    - changing in Goals

6) Context Awareness
- ability to understand, retain and use relevant info about task, past interaction, user choice, and env

- Type of Context
    - Original Goal
    - Progress till Now
    - Env till Now
    - Tool response
    - User specific preferences
    - Policy and Guardrails

- Have both short term and long term memory


## Core High Level component of Agents

1) Brains
- normally llm
- do planning, reasoning, tool selection, communication

2) Orchestrator
- framework like LangGraph
- task sequencing
- retry logic
- like manager

3) Tools
- external action
- also Knowledge Base

4) Memory
- short term memory
- long term memory

5) supervisor
- Approval Request (HITL)
- Guardrails Enforcement
- Edge Case Escalation: alert humans when conflict happens 
