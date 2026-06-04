# AI Harness Systems Design and Analysis

## Project Overview

This repository contains the deliverables for **Homework 4: AI Harness Systems Design and Analysis**. The project designs an AI Harness system called **DRL Research & Learning Assistant**, a learning and research support system for Deep Reinforcement Learning (DRL).

The main goal is not to train a new model, but to analyze how a modern AI system can use an LLM as a system controller and complete complex tasks through:

- Function calling
- Tool use
- Memory integration
- Multi-step agent workflows
- Workflow orchestration
- Evaluation and logging

The design follows the CRISP-DM process and adapts it to AI Harness system design.

## Application Scenario

The proposed system helps students, teaching assistants, and researchers explore DRL topics, search papers, compare algorithms, generate learning plans, and evaluate understanding.

Example use cases include:

- Explaining the difference between DQN, PPO, and SAC
- Searching recent DRL research directions
- Retrieving course-related knowledge
- Recommending personalized learning paths
- Generating quizzes for self-checking
- Validating answer quality before final output

## Repository Contents

| File | Description |
|---|---|
| `report.md` | Written report covering the problem definition, AI Harness architecture, tool design, workflow, orchestration, and evaluation methods |
| `infographic.md` | Visual system design using Mermaid diagrams, including architecture, workflow, sequence diagram, tool chain, and evaluation dashboard |
| `log.md` | AI-assisted design and development record, including prompts, design iterations, decisions, and revisions |

## System Design Highlights

The proposed AI Harness architecture includes:

- **LLM Controller**: Understands user intent, plans tasks, selects tools, and generates responses.
- **AI Orchestrator**: Controls workflow routing, tool execution, retries, and state transitions.
- **Tool Registry**: Defines callable functions with structured JSON schemas.
- **Memory Store**: Maintains short-term dialogue context, long-term user profiles, and knowledge memory.
- **Retrieval Layer**: Retrieves course materials and DRL-related knowledge.
- **Evaluation & Logging**: Tracks answer quality, tool call accuracy, workflow success, and user feedback.

## Tool Design

The system defines six tools:

1. `search_drl_papers`
2. `retrieve_course_knowledge`
3. `summarize_and_compare_algorithms`
4. `get_learning_profile`
5. `generate_quiz`
6. `validate_answer_quality`

These tools support paper search, course knowledge retrieval, algorithm comparison, personalization, quiz generation, and final answer validation.

## Workflow Summary

The agent workflow follows a planner-executor-reflector structure:

1. Receive user query
2. Classify intent and risk
3. Load memory and course context
4. Plan tool usage
5. Execute tools
6. Aggregate evidence
7. Generate a draft answer
8. Validate answer quality
9. Produce the final response
10. Log results and update memory

## Viewing the Infographic

The file `infographic.md` uses Mermaid diagrams. To view the diagrams properly, open it in a Markdown environment that supports Mermaid, such as:

- GitHub Markdown preview
- Obsidian
- VS Code with a Mermaid Markdown extension
- Mermaid Live Editor

## Evaluation Methods

The system evaluation is designed across three levels:

- **Offline evaluation**: fixed test set, task success rate, tool call accuracy, citation precision
- **Online evaluation**: user feedback, follow-up rate, tool failure rate, time-to-answer
- **Human evaluation**: rubric-based review by teaching assistants or students

## Conclusion

This project demonstrates how an LLM can act as a system controller inside an AI Harness. By combining structured tools, memory, orchestration, and evaluation, the system becomes more reliable, explainable, and useful than a single-turn chatbot.

