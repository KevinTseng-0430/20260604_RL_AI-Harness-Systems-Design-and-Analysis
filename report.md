# Homework 4 Written Report

## AI Harness System Design and Analysis: DRL Research & Learning Assistant

### 1. Problem Definition and Application Background

The AI application scenario designed for this assignment is the "DRL Research & Learning Assistant." Its goal is to help students, graduate researchers, and teaching assistants in a Deep Reinforcement Learning (DRL) course quickly complete DRL topic exploration, paper search, knowledge organization, course question answering, and personalized learning path planning. The focus of this system is not to train a new model, but to design an AI Harness: a system in which a Large Language Model (LLM) acts as the system controller and completes complex tasks through function calling, tool integration, memory modules, and multi-step workflow orchestration.

The DRL field is broad, fast-moving, and diverse in both algorithms and application domains. Topics such as DQN, PPO, SAC, TD3, Multi-Agent RL, Offline RL, RLHF, and Autonomous Agents each involve different assumptions, data requirements, evaluation methods, and implementation tools. If students rely only on a general chat-based AI response, they may encounter outdated information, missing citations, no learning progress tracking, inconsistent answer depth, and an inability to combine search, summarization, planning, and evaluation into one coherent process. Therefore, this system integrates an LLM, tools, short-term memory, and long-term memory through an AI Harness architecture. The AI is not only able to answer questions, but can also decide whether to search, retrieve course materials, summarize papers, generate a learning plan, and produce results through an explainable process.

The system supports the following usage scenarios:

| User | Scenario | System Output |
|---|---|---|
| Student | Does not understand the difference between PPO and SAC | Concept explanation, comparison table, recommended reading order |
| Graduate researcher | Wants to find 2024-2026 DRL research directions in embodied intelligence | Search results, paper summaries, topic clustering, research gaps |
| Teaching assistant | Wants to design one week of DRL review materials | Learning objectives, reading list, exercises, evaluation rubric |
| Project student | Wants to choose a DRL project based on personal interests | Requirement clarification, topic recommendations, tool suggestions, risk analysis |

### 2. Planning the AI Harness with CRISP-DM

This assignment follows the logic of CRISP-DM (Cross-Industry Standard Process for Data Mining), but adapts it into an AI Harness system design process:

| CRISP-DM Stage | Meaning in This System | Corresponding Design |
|---|---|---|
| Business Understanding | Clarify the user's task and success criteria | Determine whether the task is Q&A, search, summarization, learning planning, or research recommendation |
| Data Understanding | Understand available data sources | Course slides, paper databases, web search, user history |
| Data Preparation | Organize input and retrieved data | Query rewriting, document chunking, summarization, citation formatting |
| Modeling | LLM reasoning and tool selection | Function calling, tool routing, agent planning |
| Evaluation | Check answer quality and task success | Correctness, citation quality, tool success rate, user satisfaction |
| Deployment | Integrate the system into a usable service | Web UI / API / chat interface / logging pipeline |

Through CRISP-DM, the system considers not only "what answer the LLM generates," but also whether the problem is correctly understood, whether the data is reliable, whether tools are called appropriately, whether results can be evaluated, and whether the system can continuously improve.

### 3. AI System Architecture

This system adopts an AI Harness architecture composed of LLM + Tools + Memory + Orchestrator. The LLM acts as the system controller and is responsible for understanding user intent, planning steps, selecting tools, integrating tool results, and generating the final response. The Orchestrator handles process control, state management, and error handling. Tools provide external capabilities such as search, document retrieval, paper summarization, learning progress lookup, and assessment generation. Memory stores user preferences, historical questions, completed topics, and learning status.

The core system modules are:

| Module | Function |
|---|---|
| User Interface | Provides chat-based interaction, task configuration, result display, and feedback collection |
| Intent Classifier | Identifies task type, such as conceptual Q&A, paper search, comparative analysis, or learning planning |
| LLM Controller | Performs reasoning, planning, tool selection, and natural language generation |
| Orchestrator | Controls multi-step agent workflows, branches, retries, and termination conditions |
| Tool Registry | Manages callable tools, schemas, permissions, and input/output formats |
| Retrieval Layer | Retrieves content from course materials, paper databases, and notes |
| Memory Store | Stores user background, preferences, historical queries, and learning progress |
| Evaluation & Logging | Records tool calls, answer quality, errors, feedback, and improvement signals |

The data flow is as follows. After the user enters a task, the system first performs intent classification and context loading. Then the LLM Controller decides whether tools are needed based on the task. If external information is required, the Orchestrator arranges a tool chain, such as calling a search tool first, then a summarization tool, and finally a citation-checking or validation tool. After receiving tool results, the LLM integrates the evidence and performs a reflection check before producing an answer that includes conclusions, steps, citations, and follow-up suggestions.

### 4. Memory Design

The system uses three layers of memory:

| Memory Type | Stored Content | Purpose |
|---|---|---|
| Short-term Memory | Current dialogue, current task, tool results | Supports multi-turn dialogue and task continuity |
| Long-term User Memory | User level, preferences, learned topics, research interests | Supports personalized learning paths and answer depth |
| Knowledge Memory | Course slides, paper summaries, DRL topic graph, common mistakes | Supports RAG and knowledge tracking |

For example, if a student previously stated that they are familiar with supervised learning but not reinforcement learning, the system will explain PPO by first introducing policy gradient, advantage function, and on-policy learning rather than immediately moving into mathematical derivations. If the user has already studied DQN and Double DQN, the system will recommend PPO, SAC, or model-based RL as the next step instead of repeating basic materials.

### 5. Function Calling / Tool Usage Mechanism

All tools in the system define their inputs and outputs using JSON schemas, allowing the LLM to call external capabilities precisely through function calling instead of describing actions vaguely in natural language. Each tool includes a name, description, parameters, return format, and error handling policy. The Orchestrator validates whether tool inputs conform to the schema and returns tool results to the LLM in a structured format.

A typical function calling flow is:

1. The user enters: "Compare PPO, SAC, and DQN, and recommend which algorithm I should learn next."
2. The Intent Classifier identifies the task as algorithm comparison + personalized learning recommendation.
3. The LLM decides that it needs the user's learning status and calls `get_learning_profile`.
4. The LLM decides that it needs algorithm background information and calls `retrieve_course_knowledge`.
5. The LLM generates a comparison table and recommended learning path based on the results.
6. The Evaluation module checks whether the answer includes differences, suitable use cases, strengths, weaknesses, and next-step suggestions.

This mechanism reduces hallucination risk because the LLM does not need to assume the user's level or data sources without evidence. Instead, it obtains traceable information through tools.

### 6. Tool Design

The system includes the following six tools. The first three are the essential core tools:

#### Tool 1: `search_drl_papers`

Purpose: Search for DRL papers, technical reports, or benchmarks related to a specified topic.

Input schema:

```json
{
  "query": "string",
  "year_range": "string",
  "source": ["arXiv", "Google Scholar", "Semantic Scholar"],
  "max_results": "integer"
}
```

Output:

```json
{
  "papers": [
    {
      "title": "string",
      "authors": ["string"],
      "year": "integer",
      "url": "string",
      "abstract": "string",
      "relevance_score": "number"
    }
  ]
}
```

Design focus: When the user asks about recent research, research gaps, or trends in a specified year range, the LLM must call this tool instead of relying only on internal knowledge.

#### Tool 2: `retrieve_course_knowledge`

Purpose: Retrieve relevant knowledge from course slides, lecture notes, assignment descriptions, and organized notes.

Input schema:

```json
{
  "topic": "string",
  "course_week": "string",
  "top_k": "integer",
  "difficulty": "beginner | intermediate | advanced"
}
```

Output:

```json
{
  "chunks": [
    {
      "content": "string",
      "source": "string",
      "page": "integer",
      "confidence": "number"
    }
  ]
}
```

Design focus: This tool supports Retrieval-Augmented Generation (RAG), ensuring that answers align with course content. If the user asks about assignments or course-related topics, the system prioritizes course retrieval.

#### Tool 3: `summarize_and_compare_algorithms`

Purpose: Organize multiple DRL algorithms into a comparison table and learning recommendation.

Input schema:

```json
{
  "algorithms": ["string"],
  "comparison_dimensions": ["sample efficiency", "stability", "action space", "implementation difficulty"],
  "user_level": "beginner | intermediate | advanced"
}
```

Output:

```json
{
  "comparison_table": "markdown",
  "key_takeaways": ["string"],
  "recommended_order": ["string"]
}
```

Design focus: This tool can be implemented by combining the LLM or a deterministic template with the knowledge base. It is used to produce consistent and readable algorithm comparisons.

#### Tool 4: `get_learning_profile`

Purpose: Read the user's long-term learning status and preferences.

Input schema:

```json
{
  "user_id": "string"
}
```

Output:

```json
{
  "known_topics": ["string"],
  "weak_topics": ["string"],
  "preferred_style": "conceptual | mathematical | coding-oriented",
  "target": "exam | project | research"
}
```

Design focus: This tool supports personalized answers and learning path recommendations.

#### Tool 5: `generate_quiz`

Purpose: Generate a short quiz based on a topic and difficulty level to support evaluation and learning reinforcement.

Input schema:

```json
{
  "topic": "string",
  "difficulty": "beginner | intermediate | advanced",
  "num_questions": "integer",
  "question_type": "multiple_choice | short_answer | coding"
}
```

Output:

```json
{
  "questions": [
    {
      "question": "string",
      "answer": "string",
      "rubric": "string"
    }
  ]
}
```

#### Tool 6: `validate_answer_quality`

Purpose: Check the quality of the final response.

Input schema:

```json
{
  "user_query": "string",
  "draft_answer": "string",
  "required_criteria": ["correctness", "citation", "clarity", "actionability"]
}
```

Output:

```json
{
  "passed": "boolean",
  "issues": ["string"],
  "revision_suggestions": ["string"]
}
```

Design focus: This tool adds a self-check before the final answer, preventing responses that lack citations, are too vague, or do not actually solve the task.

### 7. Agent Workflow: Multi-Step Task Execution

The system uses a planner-executor-reflector workflow. The Planner plans the task, the Executor calls tools and obtains data, the Reflector checks result quality, and the Response Generator produces the final answer.

The standard process is:

1. Receive User Query  
   The system receives the user input and records the task id, user id, and timestamp.

2. Intent & Risk Classification  
   The system determines the task type, such as concept explanation, literature search, algorithm comparison, or project recommendation. If the task involves recent research, it is marked as requiring external search. If it involves homework answers, the system responds as a teaching assistant and avoids directly producing answers without supporting understanding.

3. Context Loading  
   The system loads short-term dialogue memory, user learning status, and relevant course content.

4. Planning  
   The LLM generates a tool-use plan, for example:
   - Check the user's learning level first
   - Retrieve course materials next
   - Search papers if the task involves recent research
   - Finally generate a comparison, summary, or learning plan

5. Tool Execution  
   The Orchestrator calls functions according to their tool schemas. If a tool fails, the system retries, rewrites the query, or falls back to another data source.

6. Evidence Aggregation  
   The system organizes tool results into an evidence bundle that includes sources, summaries, confidence levels, and limitations.

7. Reasoning & Draft Answer  
   The LLM generates a draft answer based on the evidence bundle. It does not expose hidden reasoning details, but provides explainable steps and citation-based support.

8. Reflection & Validation  
   The system calls `validate_answer_quality` to check whether the answer satisfies correctness, clarity, citation, and actionability criteria.

9. Final Response  
   The system outputs the final answer, tables, suggested steps, citations, and optional follow-up tasks.

10. Logging & Learning Update  
    The system writes the task type, tool calls, user feedback, errors, and successful cases into logs, and updates user memory.

### 8. AI Orchestration: Process Control and Decision-Making

The system uses a hybrid orchestration approach: rule-based routing + LLM planning. Rule-based routing is used for high-confidence decisions, such as "if the user asks for recent papers, the system must call the search tool" or "if the question involves course materials, the system should prioritize the course retrieval tool." LLM planning is used for more open-ended tasks such as research direction recommendation, learning path planning, and multi-tool composition.

The main decision rules are:

| Condition | Decision |
|---|---|
| The question contains "latest," "2025," "recent years," or "survey" | Call `search_drl_papers` |
| The question contains course, homework, exam, or slides | Call `retrieve_course_knowledge` |
| The question contains multiple algorithm names | Call `summarize_and_compare_algorithms` |
| The user asks for personalized advice | Call `get_learning_profile` |
| The user asks for practice or self-checking | Call `generate_quiz` |
| Before the final response | Call `validate_answer_quality` |

Error handling strategy:

| Problem | Handling Method |
|---|---|
| Tool returns no data | Rewrite the query and retry once |
| Results from multiple sources conflict | Mark uncertainty and list different source viewpoints |
| User question is too vague | Provide reasonable assumptions first, then offer optional directions |
| Answer quality check fails | Revise according to validation suggestions before output |
| Memory data is insufficient | Use a default beginner/intermediate assumption and state that it can be adjusted |

This architecture balances stability and flexibility. Fixed rules prevent the LLM from forgetting to call tools in important scenarios, while LLM planning allows the system to handle complex, open-ended, cross-topic tasks.

### 9. Evaluation Methods

The system evaluation is divided into offline evaluation, online evaluation, and human evaluation.

#### 9.1 Offline Evaluation

A test set is created to cover different task types:

| Test Type | Example Question | Evaluation Metric |
|---|---|---|
| Concept Q&A | What is the difference between PPO and DQN? | Correctness, clarity |
| Tool usage | Find Offline RL surveys from the last three years | Tool call accuracy, citation precision |
| Learning planning | How should I start a DRL project? | Actionability, personalization |
| Multi-step task | Help me find materials, summarize them, and create exercises | Workflow completion rate |

Main metrics:

| Metric | Definition |
|---|---|
| Task Success Rate | Whether the user's task is fully completed |
| Tool Call Accuracy | Whether the correct tool is called at the correct time |
| Citation Precision | Whether cited sources are relevant to the answer content |
| Answer Correctness | Whether experts or teaching assistants judge the content as correct |
| Workflow Completion Rate | Whether all required steps in a multi-step task are completed |
| Hallucination Rate | Proportion of unsupported or incorrect information in the answer |

#### 9.2 Online Evaluation

After deployment, the system collects user interaction data:

| Data | Purpose |
|---|---|
| Thumbs up / thumbs down | Quickly estimate answer satisfaction |
| Follow-up rate | Judge whether the answer is clear; frequent follow-up questions may indicate insufficient answers |
| Tool failure rate | Monitor the stability of APIs or retrieval tools |
| Time-to-answer | Measure system efficiency |
| Revision request rate | Judge whether answers often require modification |

#### 9.3 Human Evaluation

Teaching assistants or students are invited to score responses using a rubric:

| Dimension | 1 Point | 3 Points | 5 Points |
|---|---|---|---|
| Correctness | Many errors | Mostly correct but incomplete | Correct and complete |
| Explainability | Difficult to understand | Basic explanation | Clear, structured, with examples |
| Tool Use Reasonableness | Necessary tools were not used | Tools were used but incompletely | Tools were selected correctly and results were well integrated |
| Practicality | Not actionable | Partially useful suggestions | Directly useful for learning or research |

### 10. System Optimization Directions

Future improvements may include:

1. Add LangGraph or a similar state-machine framework to make workflow states easier to track.
2. Build a DRL knowledge graph that connects algorithms, application domains, benchmarks, and common tools.
3. Use citation-aware RAG to reduce hallucinations in paper summaries.
4. Add a multi-agent reviewer system in which a Research Agent, Teaching Agent, and Evaluation Agent review responses separately.
5. Build a dashboard to track user learning progress and system tool-use quality.

### 11. Conclusion

The DRL Research & Learning Assistant designed in this assignment demonstrates the core idea of an AI Harness: the LLM is not merely a text generator, but can serve as a system controller that completes complex tasks through function calling, tool integration, memory, and workflow orchestration. Following CRISP-DM, the system plans problem understanding, data understanding, data preparation, reasoning/modeling, evaluation, and deployment. It also designs at least six tools for search, retrieval, summarization, comparison, quiz generation, and quality validation. This architecture reduces hallucination risk, improves explainability, and brings the AI system closer to a practical learning and research assistant.

