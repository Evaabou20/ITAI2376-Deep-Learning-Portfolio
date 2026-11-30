# Module 13 – AI Agents

## Overview

This module explores the architecture, capabilities, and practical applications of intelligent AI agents. It focuses on how agents interact with their environments, process information, integrate external tools, and perform goal-oriented tasks.

## Key Topics

- Intelligent AI agents.
- Autonomous and semi-autonomous systems.
- Agent architectures.
- Goal-oriented decision-making.
- Reinforcement learning.
- External tool integration.
- Agent memory and planning.
- Cybersecurity applications.
- AI agent safety and reliability.
- Human oversight.

## What Is an AI Agent?

An AI agent is a system designed to perceive information, process inputs, make decisions, and perform actions toward a defined objective.

Unlike traditional software that primarily follows predefined instructions, advanced AI agents can incorporate learning, reasoning, planning, and adaptive decision-making.

## Types of AI Agents

| Agent Type | Description |
|---|---|
| Simple Reflex Agent | Responds to inputs using predefined rules |
| Model-Based Agent | Maintains an internal representation of its environment |
| Goal-Based Agent | Selects actions to achieve specific objectives |
| Utility-Based Agent | Evaluates actions based on their expected usefulness |
| Learning Agent | Improves its behavior through experience and feedback |
| LLM-Powered Agent | Uses language models to support reasoning and task execution |

## Core Components of an AI Agent

| Component | Function |
|---|---|
| Perception | Receives and interprets input |
| Reasoning | Processes information and evaluates possible decisions |
| Planning | Organizes tasks into structured steps |
| Memory | Stores relevant information |
| Tools | Provides access to external services and capabilities |
| Action | Executes operations or generates recommendations |
| Feedback | Supports evaluation and potential improvement |

## Practical Implementation – CyberShield AI

My individual final project, CyberShield AI, is a Process Automation Agent designed to assist with cybersecurity threat analysis.

The system analyzes:

- Suspicious emails.
- Standalone URLs.
- Security logs.

### Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Google Gemini | AI-powered threat analysis |
| VirusTotal API | Domain reputation analysis |
| Google Safe Browsing API | Standalone URL safety checks |
| Q-Learning | Simulated risk-based action policy |
| JSON | Assessment metadata storage |
| Gradio | Interactive user interface |
| GitHub | Version control and project documentation |

### Agent Decision Policy

The reinforcement learning component was trained using 2,000 simulated episodes to demonstrate a risk-based action policy.

| Risk Level | Recommended Action |
|---|---|
| Low | Monitor |
| Medium | Investigate |
| High | Escalate |
| Unknown | Request more information |

The simulated training demonstrates reinforcement learning concepts and does not establish real-world threat detection accuracy.

## Safety and Responsible AI

CyberShield AI incorporates several safeguards to support responsible cybersecurity analysis:

- Input validation.
- Prompt-based safety instructions.
- Fallback mechanisms.
- Uncertainty handling.
- Password-protected interface.
- Human-oriented recommendations.

The agent supports cybersecurity decision-making rather than replacing professional security analysts or independently executing defensive actions.

## Project Deliverables

| Deliverable | Link |
|---|---|
| Source Code | [CyberShield AI Repository](https://github.com/Evaabou20/CyberShield-AI) |
| Technical Report | [View Final Report](https://github.com/Evaabou20/CyberShield-AI/blob/main/FN_Report_EvaAbouHarb_Individual_ITAI2376.pdf) |
| Demonstration Video | [Download Demonstration](https://github.com/Evaabou20/CyberShield-AI/releases/download/v1.0.0/FN_Demo_EvaAbouHarb_Individual_ITAI2376.mp4) |
| Official Release | [Version 1.0.0](https://github.com/Evaabou20/CyberShield-AI/releases/tag/v1.0.0) |

## Real-World Applications

- Cybersecurity threat analysis.
- Intelligent process automation.
- Autonomous robotics.
- Customer support systems.
- Scientific research assistants.
- Enterprise workflow management.
- Intelligent monitoring systems.

## Research and Supporting Resources

| Resource | Relevance |
|---|---|
| [A Survey on Large Language Model Based Autonomous Agents](https://arxiv.org/abs/2308.11432) | Explores autonomous agent architectures and applications |
| [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) | Explores the integration of reasoning and action |
| [The Rise and Potential of Large Language Model Based Agents](https://arxiv.org/abs/2309.07864) | Discusses the development and potential of intelligent agents |
| [DeepLearning.AI](https://www.deeplearning.ai/) | Provides educational resources on AI agents and agentic workflows |
| [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs) | Provides technical resources for integrating Gemini into AI applications |

## Learning Reflection

This module connects theoretical AI agent concepts with practical implementation through my CyberShield AI final project.

Developing CyberShield AI allowed me to apply artificial intelligence, reinforcement learning, external API integration, structured planning, and memory management within a cybersecurity-focused application.

The project strengthened my understanding of how intelligent agents can support real-world decision-making while highlighting the importance of reliability, transparency, uncertainty handling, and responsible AI development.

## Practical Learning and Assignment Status

This module included supporting materials and a notebook related to AI agent development.

The concepts were further applied through my individual final project, CyberShield AI.

## Attribution

Course materials were provided by Professor Anna Rachapudi at Houston City College. External research papers, educational resources, and technologies are credited to their respective authors and organizations.

CyberShield AI is my original individual final project for ITAI 2376.

## Author

Eva Abou Harb – ITAI 2376, Fall 2026
