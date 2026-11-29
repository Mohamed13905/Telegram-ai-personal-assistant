
# 🤖 Telegram AI Personal Assistant
### Intelligent Multi-Agent Automation System Powered by n8n, Google Gemini & Telegram

<p align="center">
  <strong>One Assistant. Multiple Specialized AI Agents. Complete Productivity Automation.</strong>
</p>

---

## 📌 Project Overview

**Telegram AI Personal Assistant** is an intelligent, multi-functional automation system designed to simplify everyday activities through a single conversational interface.

Built using **n8n**, **Telegram Bot API**, and **Google Gemini AI**, the system enables users to interact with multiple productivity services directly from their mobile devices without manually switching between different applications.

The project follows a **Multi-Agent Architecture**, where each specialized agent is responsible for a specific functionality. A central AI Agent understands the user's request, determines the required operation, and delegates the task to the appropriate specialized workflow.

The goal is to transform Telegram into a unified personal productivity assistant capable of handling research, scheduling, email management, and task organization.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Provide a unified AI-powered assistant through Telegram.
- Reduce the time required to perform repetitive daily activities.
- Automate interactions with multiple Google services.
- Use specialized AI agents instead of relying on one general-purpose workflow.
- Support natural-language interaction without requiring users to understand technical commands.
- Build a modular architecture that can be extended with additional agents.
- Improve productivity through intelligent task routing and workflow automation.

---

## ✨ Core Features

### 🔍 1. AI Research & Web Search Agent

A specialized research agent responsible for retrieving relevant information from different online sources.

**Capabilities:**
- Perform web searches using Google Search.
- Retrieve knowledge from Wikipedia.
- Access relevant articles from Hacker News.
- Analyze retrieved information.
- Generate concise and contextual responses.

**Example User Request:**

> "Research the latest developments in Artificial Intelligence."

The AI Agent processes the request, uses the search tools, and returns a summarized result through Telegram.

### 📅 2. Google Calendar Management Agent

A dedicated agent responsible for managing the user's calendar and scheduling operations.

**Capabilities:**
- Create calendar events.
- Retrieve existing events.
- Check event availability.
- Update scheduled events.
- Delete calendar events.

**Example User Request:**

> "Schedule a meeting tomorrow at 10 AM."

The agent processes the request and uses Google Calendar tools to perform the required operation.

### 📧 3. Gmail Management Agent

A specialized email assistant that automates common Gmail operations.

**Capabilities:**
- Retrieve email messages.
- Read individual messages.
- Send new emails.
- Reply to existing emails.
- Delete email messages.

**Example User Request:**

> "Send an email to my colleague about tomorrow's meeting."

The AI Agent identifies the email operation and delegates the request to the Gmail workflow.

### ✅ 4. Google Tasks Management Agent

A dedicated productivity agent responsible for managing user tasks.

**Capabilities:**
- Create new tasks.
- Delete existing tasks.
- Process task-related requests through natural language.

**Example User Request:**

> "Create a task to finish my project documentation."

The agent processes the instruction and creates the requested task using Google Tasks.

---

## 🏗️ System Architecture

The project uses a modular Multi-Agent Architecture consisting of a central AI Agent and multiple specialized workflows.

### Architecture Components

| Component | Responsibility |
|---|---|
| Telegram Trigger | Receives incoming user messages. |
| Switch Node | Routes messages according to their input type. |
| Voice Processing | Retrieves and transcribes voice messages. |
| Image Processing | Retrieves and analyzes incoming images. |
| Central AI Agent | Understands user intent and selects the appropriate tools. |
| Gemini Chat Model | Provides AI language understanding. |
| Think Component | Supports reasoning during task execution. |
| Simple Memory | Maintains conversational context. |
| Specialized Agents | Execute service-specific operations. |
| Telegram Output | Returns results to the user. |

### Workflow Execution

1. The user sends a message through Telegram.
2. The Telegram Trigger receives the incoming update.
3. The Switch Node identifies the input type.
4. Voice messages are retrieved and transcribed, while images are retrieved and analyzed.
5. The processed input is passed to the central AI Agent.
6. The AI Agent interprets the user's intent.
7. The appropriate specialized workflow is selected.
8. The connected service executes the requested operation.
9. The result is returned to the user through Telegram.

---

## 🧠 Multi-Agent Design Philosophy

Instead of building one large workflow that handles every operation, the project separates responsibilities into independent specialized agents.

This design provides several advantages:

**1. Modularity**

Each agent has a clearly defined responsibility, making the system easier to understand and develop.

**2. Maintainability**

Changes to one service-specific workflow can be made independently without redesigning the entire system.

**3. Scalability**

New specialized agents can be integrated into the central AI Agent as the project evolves.

**4. Task Specialization**

Each workflow focuses on the tools and operations required for its specific service.

**5. Centralized Interaction**

Users interact with one Telegram assistant instead of communicating with multiple independent bots.

---

## 🔄 Workflow Architecture

The automation is implemented using n8n workflows.

The main workflow acts as the orchestration layer, while specialized workflows handle individual services.

### Main Workflow

**Input Layer**
- Telegram Trigger
- Switch Node
- Voice Message Retrieval
- Audio Transcription
- Image Retrieval
- Image Analysis

**AI Processing Layer**
- Central AI Agent
- Google Gemini Chat Model
- Think
- Simple Memory

**Specialized Execution Layer**
- Web Search Agent
- Google Calendar Agent
- Gmail Agent
- Google Tasks Agent

**Output Layer**
- Telegram Send Message

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Telegram Bot API | Main user interface |
| Google Gemini AI | Natural-language understanding |
| Google Search | Web research |
| Wikipedia | Knowledge retrieval |
| Hacker News | Article and technology research |
| Google Calendar API | Calendar management |
| Gmail API | Email automation |
| Google Tasks API | Task management |
| Simple Memory | Conversational context |

---

## 🔐 Security & Reliability

Security and reliability are important considerations when integrating personal productivity services.

The project follows these principles:

- Store credentials securely using n8n Credentials.
- Avoid hardcoding API keys and authentication tokens.
- Use authorized Google account connections.
- Grant only the permissions required by each integration.
- Avoid exposing private user information in execution logs.
- Handle missing information and incomplete requests.
- Return clear error messages when external services fail.
- Confirm successful operations only after receiving service confirmation.

**Important:** Never upload Telegram Bot Tokens, Google OAuth credentials, API keys, or private account information to a public repository.

---

## ⚙️ Installation & Setup

### Prerequisites

Before running the project, make sure you have:

- An active n8n instance.
- A Telegram account.
- A Telegram Bot created through BotFather.
- Google account access.
- Google Gemini API credentials.
- The required Google service permissions.
- Access to the required search integrations.

### Configuration Steps

**Step 1 — Set Up n8n**

Install or access an n8n instance.

**Step 2 — Configure Telegram**

Create a Telegram bot using BotFather and connect its credentials to the Telegram Trigger node.

**Step 3 — Configure AI Model**

Connect Google Gemini credentials and configure the central AI Agent.

**Step 4 — Connect Google Services**

Authorize the required integrations:

- Google Calendar
- Gmail
- Google Tasks

**Step 5 — Configure Search Tools**

Connect the search and research tools used by the research workflow.

**Step 6 — Import Workflows**

Import the exported n8n workflow JSON files into your n8n instance and configure their credentials and connections.

**Step 7 — Test & Activate**

Test each specialized agent independently, then activate the main Telegram workflow.

---

## 📊 Monitoring & Performance

The following KPIs can be used to evaluate system performance:

| KPI | Measurement |
|---|---|
| Execution Success Rate | Percentage of successfully completed operations. |
| Response Time | Time between receiving a Telegram message and returning the response. |
| Error Rate | Percentage of failed workflow executions. |
| Human Intervention Rate | Percentage of requests requiring manual clarification or recovery. |
| Cost per Request | AI and automation cost per completed request. |

These metrics help identify workflow bottlenecks, improve reliability, and monitor operating costs.

---

## 🚀 Future Improvements

Potential future enhancements include:

- Adding more specialized AI agents.
- Supporting additional productivity platforms.
- Improving long-term conversational memory.
- Adding more advanced voice interaction capabilities.
- Introducing user preferences and personalized settings.
- Implementing more detailed execution monitoring.
- Improving error recovery and retry mechanisms.

These are planned extensions and are not claimed as currently implemented features.

---

## 📁 Repository Structure

A suggested repository organization:

```text
telegram-ai-personal-assistant/
│
├── README.md
│
├── workflows/
│   ├── main-workflow.json
│   ├── search-agent.json
│   ├── calendar-agent.json
│   ├── gmail-agent.json
│   └── tasks-agent.json
│
├── docs/
│   ├── workflow.png
│   └── documentation.docx
│
└── .gitignore
```

*The structure above is a suggested organization for publishing the project. Add only workflow exports and documentation files that are actually available.*

---

## 🎓 Project Scope

This project demonstrates the practical application of:

- AI Agent Orchestration.
- Multi-Agent System Design.
- Workflow Automation.
- Natural Language Processing.
- API Integration.
- Conversational AI.
- Productivity Automation.

The current documented implementation focuses on four specialized capabilities: Web Search, Google Calendar, Gmail, and Google Tasks.

---

## 👨‍💻 Project Information

**Project Name:** Telegram AI Personal Assistant

**Category:** AI Automation / Multi-Agent Systems

**Automation Platform:** n8n

**AI Model:** Google Gemini

**User Interface:** Telegram

**Architecture:** Central AI Agent + Specialized Workflows

---

<p align="center">
  <strong>Built to make everyday productivity smarter, simpler, and more automated.</strong>
</p>
