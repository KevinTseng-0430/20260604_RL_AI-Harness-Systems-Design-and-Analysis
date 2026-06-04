# Homework 4 Infographic

## DRL Research & Learning Assistant: AI Harness System Design

> This file uses Mermaid diagrams to present the AI system architecture, orchestration workflow, and function calling / tool chain. It can be viewed in Markdown editors that support Mermaid, such as GitHub, Obsidian, or other Markdown-to-PDF tools.

---

## 1. AI System Architecture

```mermaid
flowchart LR
    U[User<br/>Student / TA / Researcher] --> UI[Chat / Web UI]
    UI --> IC[Intent Classifier<br/>Task + Risk Type]
    IC --> ORCH[AI Orchestrator<br/>Routing + State Control]
    ORCH --> LLM[LLM Controller<br/>Planner + Reasoner + Writer]

    LLM <--> STM[(Short-term Memory<br/>Current Dialogue)]
    LLM <--> LTM[(Long-term User Memory<br/>Profile + Progress)]
    LLM <--> KM[(Knowledge Memory<br/>Course Notes + Paper Summaries)]

    ORCH --> TR[Tool Registry<br/>Function Schemas]
    TR --> T1[search_drl_papers]
    TR --> T2[retrieve_course_knowledge]
    TR --> T3[summarize_and_compare_algorithms]
    TR --> T4[get_learning_profile]
    TR --> T5[generate_quiz]
    TR --> T6[validate_answer_quality]

    T1 --> EXT[External Sources<br/>arXiv / Scholar / Semantic Scholar]
    T2 --> COURSE[Course Materials<br/>Slides / HW / Notes]
    T4 --> PROFILE[User Profile DB]
    T6 --> EVAL[Evaluation & Logging]

    LLM --> RG[Response Generator<br/>Answer + Tables + Suggestions]
    RG --> UI
    UI --> FB[User Feedback]
    FB --> EVAL
    EVAL --> LTM
```

---

## 2. CRISP-DM Mapping for AI Harness

```mermaid
flowchart TD
    A[Business Understanding<br/>Clarify User Goal] --> B[Data Understanding<br/>Identify Sources]
    B --> C[Data Preparation<br/>Retrieve, Filter, Summarize]
    C --> D[Modeling<br/>LLM Planning + Function Calling]
    D --> E[Evaluation<br/>Quality, Tool Accuracy, Citations]
    E --> F[Deployment<br/>Chat UI, Logs, Memory Update]
    E -->|Not Good Enough| C
    F -->|New Feedback| A
```

---

## 3. Agent Workflow / Orchestration Flow

```mermaid
flowchart TD
    Q[User Query] --> S1[Step 1<br/>Intent & Risk Classification]
    S1 --> D1{Need Latest<br/>External Info?}
    D1 -->|Yes| P1[Call search_drl_papers]
    D1 -->|No| D2{Related to Course<br/>Materials?}

    P1 --> E1[Evidence Bundle]
    D2 -->|Yes| P2[Call retrieve_course_knowledge]
    D2 -->|No| D3{Need Personalization?}

    P2 --> E1
    D3 -->|Yes| P3[Call get_learning_profile]
    D3 -->|No| PLAN[LLM Planner]
    P3 --> PLAN
    E1 --> PLAN

    PLAN --> D4{Task Type}
    D4 -->|Algorithm Comparison| P4[Call summarize_and_compare_algorithms]
    D4 -->|Practice| P5[Call generate_quiz]
    D4 -->|Open-ended Analysis| R1[LLM Draft Answer]

    P4 --> R1
    P5 --> R1
    R1 --> V[Call validate_answer_quality]
    V --> PASS{Passed?}
    PASS -->|No| REV[Revise Answer<br/>or Call Tools Again]
    REV --> R1
    PASS -->|Yes| FINAL[Final Response]
    FINAL --> LOG[Logging + Memory Update]
```

---

## 4. Function Calling / Tool Chain Sequence

Example task: "Help me find recent DRL research directions in embodied intelligence, summarize the key points, and recommend project topics."

```mermaid
sequenceDiagram
    participant User
    participant UI as Chat UI
    participant Orchestrator
    participant LLM as LLM Controller
    participant Search as search_drl_papers
    participant RAG as retrieve_course_knowledge
    participant Profile as get_learning_profile
    participant Eval as validate_answer_quality
    participant Memory

    User->>UI: Ask for recent DRL embodied AI directions
    UI->>Orchestrator: Send query + user_id
    Orchestrator->>LLM: Classify intent and plan
    LLM-->>Orchestrator: Need search + course context + profile
    Orchestrator->>Search: query="DRL embodied AI 2024 2025 2026"
    Search-->>Orchestrator: papers + abstracts + URLs
    Orchestrator->>RAG: topic="embodied AI, DRL, robotics"
    RAG-->>Orchestrator: related course chunks
    Orchestrator->>Profile: user_id
    Profile-->>Orchestrator: known topics + weak topics + target
    Orchestrator->>LLM: Evidence bundle
    LLM-->>Orchestrator: Draft answer with research directions
    Orchestrator->>Eval: Check correctness, clarity, citations, actionability
    Eval-->>Orchestrator: passed + revision suggestions
    Orchestrator->>LLM: Revise if needed
    LLM-->>UI: Final answer
    Orchestrator->>Memory: Log task + update learning state
```

---

## 5. Tool Design Summary

| Tool | Trigger Condition | Main Output | Purpose |
|---|---|---|---|
| `search_drl_papers` | Latest research, survey, year-specific query | Paper list, abstracts, URLs | Reduce outdated answers |
| `retrieve_course_knowledge` | Course, homework, exam, lecture topic | Relevant chunks, page/source | Align with course content |
| `summarize_and_compare_algorithms` | Multiple algorithms in query | Comparison table, takeaways | Stable structured explanation |
| `get_learning_profile` | Personalized learning or project advice | Known topics, weak topics, target | Adaptive response |
| `generate_quiz` | Practice or self-check request | Questions, answers, rubric | Learning evaluation |
| `validate_answer_quality` | Before final response | Pass/fail, issues, suggestions | Quality gate |

---

## 6. Evaluation Dashboard Concept

```mermaid
flowchart LR
    LOG[System Logs] --> M1[Task Success Rate]
    LOG --> M2[Tool Call Accuracy]
    LOG --> M3[Citation Precision]
    LOG --> M4[Hallucination Rate]
    LOG --> M5[User Satisfaction]

    M1 --> DASH[Evaluation Dashboard]
    M2 --> DASH
    M3 --> DASH
    M4 --> DASH
    M5 --> DASH

    DASH --> IMP[System Improvement<br/>Prompt Update / Tool Tuning / Memory Policy]
```

