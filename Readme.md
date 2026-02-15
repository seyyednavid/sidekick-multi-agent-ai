# Sidekick – Autonomous Multi-Agent AI Co-Worker

Sidekick is an autonomous AI agent system built using LangGraph, LangChain, OpenAI, Playwright, and Gradio. It is designed to function as a digital co-worker capable of planning, executing, evaluating, and refining tasks until predefined success criteria are satisfied.

Unlike traditional chatbots that generate a single response and terminate, Sidekick implements an iterative reasoning loop powered by structured state management and dual-agent orchestration (Worker + Evaluator).

This project demonstrates practical multi-agent architecture, tool integration, controlled workflow execution, and autonomous refinement.

---

## Architecture Diagram

<p align="center">
  <img src="images/sidekick_architecture.png" alt="Sidekick Architecture" width="800"/>
</p>

---

# Project Objective

The goal of this project is to design and implement a self-reflective AI system that behaves like a collaborative teammate.

The system:

1. Accepts a task and explicit success criteria.
2. Attempts to complete the task using reasoning and tools.
3. Evaluates its own output.
4. Retries automatically if the result does not satisfy the criteria.
5. Stops only when the task is completed successfully or user clarification is required.

This mirrors real-world professional workflow:

Task → Attempt → Review → Improve → Deliver

---

# Architectural Overview

Sidekick is built using LangGraph as a state-driven execution engine. The workflow consists of three main nodes:

- Worker Agent
- Tool Execution Node
- Evaluator Agent

Execution Flow:

START  
→ Worker  
→ (Tool Node if tool calls exist)  
→ Evaluator  
→ Decision  
  • If success → END  
  • If clarification required → END  
  • If insufficient → Worker (retry loop)

This loop continues until the evaluator signals completion.

---

# Dual-Agent Design

## Worker Agent

The Worker is responsible for solving the task.

It receives:
- User message
- Success criteria
- Previous evaluator feedback (if any)
- Full conversation history

Capabilities:
- Reasoning using GPT-4o-mini
- Calling external tools
- Generating structured answers
- Asking clarification questions when needed

If the evaluator rejects its output, the Worker integrates the feedback into its next reasoning cycle.

---

## Evaluator Agent

The Evaluator acts as a quality controller.

It analyzes:
- Entire conversation history
- Original user request
- Defined success criteria
- Worker’s latest output

It returns structured output:

{
  feedback: str,
  success_criteria_met: bool,
  user_input_needed: bool
}

These values directly control the graph’s routing logic.

This separation of execution and evaluation increases reliability and alignment.

---

# State Management (Core Mechanism)

The system operates using a shared state object passed between nodes.

State structure:

- messages: list of conversation messages
- success_criteria: string defining completion conditions
- feedback_on_work: evaluator feedback
- success_criteria_met: boolean flag
- user_input_needed: boolean flag

Key Design Principles:

• Messages are appended, not overwritten  
• Nodes update only partial state  
• Evaluator updates control flags  
• Worker reads evaluator feedback  
• State is the single source of truth  

This architecture enables deterministic loop control and iterative refinement.

---

# Tool Integration Layer

Sidekick integrates several external tools to extend its capabilities beyond pure language generation.

Integrated Tools:

• Google Serper API – live web search  
• Playwright Browser – real browser automation and page interaction  
• Python REPL Tool – dynamic Python execution  
• File Management Toolkit – read/write files  
• Wikipedia API Tool – structured factual lookup  
• Push Notification Tool – Pushover integration  

Why both Serper and Playwright?

Serper retrieves fast search results.  
Playwright enables actual interaction with live web pages.

Together they enable retrieval + extraction workflows.

---

# Iterative Reasoning Example

User request:
“Find the latest USD exchange rate and summarize it in 3 bullet points.”

Execution steps:

1. Worker calls search tool
2. Worker opens source using Playwright
3. Worker extracts data
4. Worker generates summary
5. Evaluator checks success criteria
6. If incomplete → Worker retries with feedback
7. Loop ends when success_criteria_met == True

This transforms the system from reactive Q&A into goal-driven execution.

---

# Memory and Threading

Sidekick uses LangGraph's MemorySaver to persist state across graph transitions.

Each execution is associated with a thread_id to ensure consistent state tracking during iterative cycles.

Resetting the UI creates a new Sidekick instance and clears all state.

---

# User Interface (Gradio)

The system includes a web-based UI built with Gradio.

Interface Components:

• Chatbot display window  
• Task input field  
• Success criteria input field  
• Go button (execute workflow)  
• Reset button (clear state and reinitialize agent)

When the UI loads:
- A new Sidekick instance is initialized
- Tools are prepared
- Browser session is created

Each submission triggers one full graph execution cycle.

---

# Engineering Characteristics

This project demonstrates:

• Multi-agent orchestration  
• Structured state-based workflow control  
• Tool-augmented reasoning  
• Autonomous evaluation loop  
• Real browser automation  
• Controlled stopping conditions  
• Clean separation of responsibilities  

It moves beyond simple prompt engineering into workflow engineering.

---

# Technology Stack

- Python
- LangGraph
- LangChain
- OpenAI GPT-4o-mini
- Playwright
- Google Serper API
- Gradio
- Pydantic
- Asyncio

---

# Installation

## Install dependencies:

pip install -r requirements.txt

## Set environment variables:

##### OpenAI
- OPENAI_API_KEY=your_openai_key_here

##### Web Search (Google Serper)
- SERPER_API_KEY=your_serper_key_here

##### Push Notifications (Pushover)
- PUSHOVER_TOKEN=your_pushover_token
- PUSHOVER_USER=your_pushover_user

##### Optional: LangSmith Tracing
- LANGSMITH_API_KEY=your_langsmith_key
- LANGSMITH_PROJECT=LangGraph
- LANGSMITH_ENDPOINT=https://api.smith.langchain.com
- LANGSMITH_TRACING=true


Run the application:

python app.py

---
