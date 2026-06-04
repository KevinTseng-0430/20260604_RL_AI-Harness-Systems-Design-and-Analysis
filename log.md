# log.md

## AI-Assisted Design and Development Record

### 1. Assignment Requirement Summary

Summary of the user's original request:

```text
Help me complete the assignment based on the requirements.
The content should be as rich and complete as possible.
It can follow CRISP-DM.
The assignment topic is AI Harness Systems Design and Analysis.
Required deliverables: written report, infographic, and log.md.
```

Key assignment requirements:

1. Select an AI application scenario.
2. Complete an AI Harness system design.
3. Include an LLM + tools + memory architecture.
4. Explain function calling / tool usage.
5. Design at least three tools.
6. Explain the agent workflow.
7. Explain evaluation methods.
8. Explain AI orchestration and decision-making.
9. Produce a written report, infographic, and log.md.

### 2. AI Interaction Record

#### Prompt 1

```text
Help me complete the assignment based on the requirements.
The content should be as rich and complete as possible.
It can follow CRISP-DM.
Homework 4 — AI Harness Systems Design and Analysis ...
```

#### AI Response and Actions

The AI first inspected the current folder and confirmed that there were no existing reports or templates in the working directory. Therefore, it decided to directly create the three main deliverable files:

1. `report.md`
2. `infographic.md`
3. `log.md`

The AI selected "DRL Research & Learning Assistant" as the application scenario for the following reasons:

| Consideration | Design Decision |
|---|---|
| The user provided a DRL survey summary image | Choose an AI application related to DRL course content |
| The assignment requires AI Harness design | Design the LLM as a system controller |
| Tool use is required | Add paper search, course retrieval, and algorithm comparison tools |
| CRISP-DM can be followed | Map CRISP-DM to the AI Harness design process |
| An infographic is required | Use Mermaid to visualize the architecture, workflow, and sequence diagram |

### 3. Design Iteration Process

#### Iteration 1: Confirming the Application Scenario

Initial candidate scenarios included:

| Candidate Scenario | Advantages | Limitations |
|---|---|---|
| Search assistant | Easy to design search tools | Weak connection to the DRL course |
| Customer service system | Common AI Harness example | Lower originality |
| Data analysis agent | Can be combined with CRISP-DM | May focus more on data analysis than DRL |
| Educational assistant | Matches course needs | Requires personalization and evaluation design |
| DRL research and learning assistant | Combines search, education, research, and DRL | More complex, but more complete |

The final choice was "DRL Research & Learning Assistant" because it satisfies the assignment requirements for problem definition, tool design, agent workflow, evaluation, and orchestration while also aligning with the course theme.

#### Iteration 2: Applying CRISP-DM

The original CRISP-DM process is a data mining methodology that includes:

1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Modeling
5. Evaluation
6. Deployment

This assignment adapts CRISP-DM into an AI Harness system design process:

| CRISP-DM | AI Harness Mapping |
|---|---|
| Business Understanding | Understand user tasks and success criteria |
| Data Understanding | Identify available data sources, such as course materials, papers, and user memory |
| Data Preparation | Query rewriting, RAG retrieval, summarization, and formatting |
| Modeling | LLM planning, function calling, and tool selection |
| Evaluation | Evaluate answer correctness, tool usage, and user satisfaction |
| Deployment | Integrate the system into a chat UI / API / logging pipeline |

This design allows the report to describe not only the AI system architecture, but also the full system analysis process.

#### Iteration 3: Tool Design

The assignment requires at least three tools. To make the design more complete, six tools were designed:

1. `search_drl_papers`
2. `retrieve_course_knowledge`
3. `summarize_and_compare_algorithms`
4. `get_learning_profile`
5. `generate_quiz`
6. `validate_answer_quality`

Design principles:

| Principle | Explanation |
|---|---|
| Tools should be complementary | Search, retrieval, summarization, personalization, quiz generation, and quality validation |
| Inputs and outputs should be structured | Describe them using JSON schemas |
| Tools should support orchestration | Each tool has a clear trigger condition |
| Tools should reduce LLM hallucination | Search and retrieval tools provide evidence |
| Tools should support evaluation | Quality validation and quiz tools support assessment |

#### Iteration 4: Workflow Design

At first, the simplest process considered was "user asks a question -> LLM answers." However, this was not enough to demonstrate the value of an AI Harness. Therefore, the design was changed into a planner-executor-reflector architecture:

1. Intent & Risk Classification
2. Context Loading
3. Planning
4. Tool Execution
5. Evidence Aggregation
6. Draft Answer
7. Reflection & Validation
8. Final Response
9. Logging & Memory Update

This workflow clearly shows how the AI performs decision-making and how it checks answer quality before responding.

#### Iteration 5: Evaluation Design

Evaluation is not only about whether an answer is good. It is divided into three layers:

| Evaluation Type | Purpose |
|---|---|
| Offline Evaluation | Use a fixed test set to evaluate correctness and tool call accuracy |
| Online Evaluation | Use real user interactions to evaluate satisfaction, follow-up rate, and tool failure rate |
| Human Evaluation | Ask teaching assistants or students to evaluate correctness and practicality using a rubric |

This corresponds to the grading criteria for system completeness, workflow clarity, and evaluation methods.

### 4. Architecture Adjustments and Design Decisions

#### Decision 1: Use Hybrid Orchestration

The system uses rule-based routing + LLM planning.

Reasons:

| Method | Advantages | Limitations |
|---|---|---|
| Pure LLM planning | Highly flexible | May forget to call necessary tools |
| Rule-based routing | Stable and controllable | Not flexible enough for open-ended tasks |
| Hybrid orchestration | Combines stability and flexibility | Requires clear rule design |

Hybrid orchestration was selected so the system can force tool usage in high-risk scenarios such as recent paper search while still using LLM planning for open-ended tasks such as project recommendations.

#### Decision 2: Add a Quality Validation Tool

The tool `validate_answer_quality` was added as a quality gate before the final response.

Reasons:

1. Reduce hallucination.
2. Ensure that answers contain necessary information.
3. Integrate evaluation with workflow.
4. Give the system a self-reflection mechanism.

#### Decision 3: Divide Memory into Three Layers

Memory is designed as:

1. Short-term Memory
2. Long-term User Memory
3. Knowledge Memory

Reasons:

| Memory | Purpose |
|---|---|
| Short-term | Maintain the current dialogue context |
| Long-term User | Support personalization and learning progress tracking |
| Knowledge | Store course knowledge and paper summaries |

This avoids mixing all information into one database and makes the system design clearer.

### 5. Problem Analysis and Revision Process

#### Problem 1: How to avoid making the report look like a generic chatbot design?

Revision approach:

1. Emphasize the LLM as a system controller.
2. Add Tool Registry, Orchestrator, Memory, and Evaluation & Logging.
3. Describe function calling schemas.
4. Use a multi-step workflow instead of a single-turn response.

#### Problem 2: How to connect CRISP-DM with AI Harness?

Revision approach:

Each CRISP-DM stage was mapped to an AI Harness design element:

| CRISP-DM | Revised Content |
|---|---|
| Business Understanding | User tasks and success criteria |
| Data Understanding | Course materials, papers, and memory data sources |
| Data Preparation | RAG, query rewriting, and summarization |
| Modeling | LLM planning + tool use |
| Evaluation | Multi-layer evaluation |
| Deployment | UI, API, and logging |

#### Problem 3: How to make the infographic clear?

Revision approach:

The infographic was divided into multiple diagrams:

1. AI system architecture
2. CRISP-DM mapping
3. Agent workflow
4. Sequence diagram
5. Tool summary
6. Evaluation dashboard

This is easier to read than a single oversized diagram and fully covers the assignment requirements.

### 6. Final Deliverable Files

| File | Content |
|---|---|
| `report.md` | Written report content covering problem definition, system design, tools, workflow, and evaluation |
| `infographic.md` | Mermaid visualization diagrams including architecture, workflow, and sequence diagram |
| `log.md` | AI-assisted design and development record, including prompts, iterations, design decisions, and revisions |

### 7. Possible Future Improvements

To further strengthen this assignment, the following additions could be made:

1. Export `infographic.md` as PNG or PDF.
2. Format `report.md` into an IEEE two-column layout.
3. Add more concrete DRL examples, such as use cases for DQN, PPO, SAC, RLHF, and MARL.
4. Add a system API mockup or LangGraph node design.
5. Add example questions for the evaluation dataset.
