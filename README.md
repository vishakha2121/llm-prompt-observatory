# 🧪 Generative AI Model Behavior Laboratory
### An Experimental Platform for Studying, Measuring, and Visualizing Generative AI Behavior

<p align="center">

  <img src="https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Google%20Gemini-AI%20Engine-4285F4?logo=googlegemini&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/TailwindCSS-Styling-06B6D4?logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" />

</p>

<p align="center">
  <b>Understand AI Behavior. Experiment with Prompts. Measure Model Responses.</b>
</p>

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Problem Statement](#-problem-statement)
3. [Project Objectives](#-project-objectives)
4. [Key Features](#-key-features)
5. [Core Experimental Dimensions](#-core-experimental-dimensions)
6. [System Architecture](#-system-architecture)
7. [Technology Stack](#-technology-stack)
8. [Project Directory Structure](#-project-directory-structure)
9. [How the Application Works](#-how-the-application-works)
10. [Prompt Engineering Laboratory](#-prompt-engineering-laboratory)
11. [Experimental Evaluation Framework](#-experimental-evaluation-framework)
12. [Model Configuration and Parameter Analysis](#-model-configuration-and-parameter-analysis)
13. [Analytics and Visualization](#-analytics-and-visualization)
14. [Database Architecture](#-database-architecture)
15. [Backend API Documentation](#-backend-api-documentation)
16. [Installation and Setup](#-installation-and-setup)
17. [Environment Configuration](#-environment-configuration)
18. [Running the Application](#-running-the-application)
19. [Example Experiments](#-example-experiments)
20. [Testing](#-testing)
21. [Performance and Optimization](#-performance-and-optimization)
22. [Security Considerations](#-security-considerations)
23. [Limitations](#-limitations)
24. [Future Enhancements](#-future-enhancements)
25. [Learning Outcomes](#-learning-outcomes)
26. [Use Cases](#-use-cases)
27. [Troubleshooting](#-troubleshooting)
28. [Contributing](#-contributing)
29. [License](#-license)
30. [Author](#-author)

---

# 🔬 Project Overview

**Generative AI Model Behavior Laboratory** is an interactive experimental platform designed to investigate how different prompting strategies, contextual information, task categories, and model-generation parameters influence the behavior of Large Language Models (LLMs).

The platform provides a structured environment where users can create experiments, generate multiple prompt variations, execute them through Google's Gemini API, collect model responses, evaluate output characteristics, and visualize experimental results.

Instead of treating AI-generated responses as isolated outputs, this project approaches generative AI as an experimental system whose behavior can be studied through measurable variables.

For example:

- Does a role-based prompt generate more domain-specific answers than a zero-shot prompt?
- Does adding examples improve the relevance of generated responses?
- How does context length influence response quality and latency?
- Does increasing temperature produce more diverse outputs?
- How do summarization, translation, question answering, and code-generation tasks respond to different prompting strategies?

The application makes these experiments easier to perform, compare, analyze, and document.

### Core Concept

The fundamental idea is:

**Same Task + Different Prompt Structure + Different Context + Different Model Configuration = Different AI Behavior**

The platform captures these differences and presents them through structured comparisons and analytical dashboards.

---

# 🎯 Problem Statement

Generative AI models can produce significantly different responses depending on how users formulate prompts, provide context, define instructions, and configure generation parameters.

However, understanding these behavioral differences is difficult without a systematic experimentation environment.

Common challenges include:

1. Lack of structured prompt experimentation.
2. Difficulty comparing multiple prompt-engineering strategies.
3. Limited visibility into response latency and token consumption.
4. Difficulty identifying how contextual information affects generated outputs.
5. No centralized storage for experimental configurations and results.
6. Lack of quantitative indicators for comparing generated responses.
7. Difficulty identifying patterns across multiple experiments.

This project addresses these challenges by developing a centralized laboratory for generative AI experimentation.

### Proposed Solution

The system provides:

- An experiment management interface.
- Automated prompt-variant generation.
- Gemini-powered response generation.
- Configurable model parameters.
- Response comparison capabilities.
- Automated heuristic evaluation.
- Historical experiment tracking.
- Analytical dashboards and charts.

---

# 🚀 Project Objectives

The primary objectives are:

1. Build an interactive web-based environment for generative AI experimentation.
2. Investigate the relationship between prompt structures and model behavior.
3. Analyze the effect of contextual information on AI-generated responses.
4. Compare model behavior across different task categories.
5. Experiment with temperature and top-p generation parameters.
6. Measure response latency and estimated token usage.
7. Implement similarity-based response comparison.
8. Develop lightweight automated response evaluation metrics.
9. Store experimental configurations and outputs in a relational database.
10. Visualize experimental results using interactive charts.
11. Build a modular, maintainable backend using FastAPI.
12. Develop a responsive frontend using React and Tailwind CSS.

---

# ✨ Key Features

## 1. Interactive Experiment Management

Create and manage experiments from a centralized dashboard.

Each experiment can contain:

- Experiment name.
- Description.
- Task category.
- Context configuration.
- Prompt structure.
- Model configuration.
- Execution status.
- Creation timestamp.

Users can organize experiments and review previously generated results.

## 2. Multi-Strategy Prompt Engineering

Automatically construct and execute different prompt structures.

Supported strategies include:

- Zero-shot prompting.
- Few-shot prompting.
- Chain-of-thought-style prompting.
- Role-based prompting.

Each structure can be evaluated using the same underlying task to understand how instruction design influences the generated output.

## 3. Context Variation Analysis

Study how different contextual conditions influence responses.

Supported context configurations:

- No additional context.
- Short context.
- Long context.
- Irrelevant context.
- Domain-specific context.

The platform allows users to compare responses generated under different contextual conditions.

## 4. Multiple Task Categories

Experiment with different categories of generative AI tasks.

| Task Category | Description |
|---|---|
| Question Answering | Generate answers based on user questions and available context. |
| Summarization | Condense long-form content into shorter summaries. |
| Translation | Translate text between supported languages. |
| Code Generation | Generate programming solutions from natural-language instructions. |
| Creative Writing | Generate stories, ideas, and creative content. |
| Text Classification | Categorize text according to specified criteria. |
| Information Extraction | Extract structured information from unstructured text. |

## 5. Model Configuration Playground

Experiment with configurable generation parameters.

Supported settings:

- Model name.
- Temperature.
- Top-p.
- Maximum output tokens.

Users can execute the same prompt using different configurations and compare the resulting outputs.

## 6. Response Comparison Engine

Compare multiple AI-generated responses.

Comparison metrics include:

- Text similarity.
- Response length.
- Estimated token usage.
- Generation latency.
- Relevance score.
- Coherence heuristic score.

The comparison interface provides side-by-side response inspection.

## 7. Automated Evaluation

The application calculates lightweight heuristic evaluation scores.

These scores help identify differences between generated responses.

Evaluation includes:

- Keyword overlap.
- Text similarity.
- Sentence-based coherence indicators.
- Response length analysis.

These metrics are experimental indicators, not authoritative measurements of factual accuracy or human-perceived quality.

## 8. Analytics Dashboard

Visualize experiment history and model behavior through interactive charts.

Dashboard metrics include:

- Total experiments.
- Total model executions.
- Average response latency.
- Average similarity score.
- Token consumption.
- Prompt structure distribution.
- Task-wise response statistics.

## 9. Persistent Experiment History

SQLite stores experimental records and generated outputs.

Users can retrieve previous experiments and analyze historical results without repeating every API call.

## 10. Modern User Interface

The frontend follows a modern dark-themed design system.

Design characteristics:

- Dark background.
- Purple and indigo gradients.
- Glassmorphism-inspired cards.
- Responsive layouts.
- Interactive charts.
- Smooth transitions.
- Reusable UI components.
- Loading indicators.
- Toast notifications.
- Empty states and error handling.

---

# 🧠 Core Experimental Dimensions

The platform studies four primary dimensions.

## Dimension 1: Prompt Structures

Investigates how instruction formatting affects AI behavior.

| Structure | Description |
|---|---|
| Zero-shot | Direct instruction without examples. |
| Few-shot | Instruction accompanied by examples. |
| Chain-of-thought-style | Encourages structured explanations or intermediate reasoning summaries. |
| Role-based | Assigns a specific role or professional identity to the model. |

Example task:

"Explain how machine learning works."

The same task can be submitted using four different prompt structures.

The generated responses can then be compared using similarity, length, latency, and evaluation indicators.

## Dimension 2: Context Variations

Investigates how additional information influences the model's response.

| Context Type | Description |
|---|---|
| No Context | Only the user question is provided. |
| Short Context | A limited amount of background information is provided. |
| Long Context | A larger contextual passage is supplied. |
| Irrelevant Context | Unrelated information is included. |
| Domain Context | Specialized information relevant to the task is provided. |

Research questions:

- Does additional context improve relevance?
- Does irrelevant context distract the model?
- Does longer context increase generation latency?
- Does contextual information change the structure of the answer?

## Dimension 3: Task Types

Investigates whether different task categories respond differently to prompting strategies.

Examples:

- Summarization.
- Question answering.
- Translation.
- Code generation.
- Creative writing.
- Text classification.

The same prompt structure may produce different results across different task types.

## Dimension 4: Model Configuration

Investigates how generation settings influence response characteristics.

| Parameter | Purpose |
|---|---|
| Temperature | Controls generation randomness and variability. |
| Top-p | Controls nucleus sampling. |
| Max Output Tokens | Limits the maximum generated response length. |
| Model Variant | Allows comparison between available Gemini model versions. |

Note: Generation parameters are not equivalent to fine-tuning. This project studies inference-time configuration changes, not the training or weight-update process of an LLM.

---

# 🏗️ System Architecture

The application follows a modular, layered architecture.

### High-Level Architecture

```text
                   USER
                    |
                    v
        +-------------------------+
        |     React Frontend      |
        |       Vite + UI         |
        +-------------------------+
                    |
                    v
        +-------------------------+
        |       Axios API         |
        +-------------------------+
                    |
                    v
        +-------------------------+
        |      FastAPI Server     |
        +-------------------------+
                    |
          +---------+---------+
          |                   |
          v                   v
  +---------------+   +----------------+
  | API Routers   |   | Validation     |
  |               |   | Pydantic       |
  +---------------+   +----------------+
          |
          v
  +----------------------------------+
  |          Service Layer           |
  |                                  |
  | Gemini Service                   |
  | Prompt Builder                   |
  | Experiment Service               |
  | Comparison Service               |
  | Evaluation Service               |
  | Analytics Service                |
  +----------------------------------+
          |
          v
  +----------------------------------+
  |          Repository Layer        |
  +----------------------------------+
          |
          v
  +----------------------------------+
  |       SQLAlchemy ORM             |
  +----------------------------------+
          |
          v
  +----------------------------------+
  |        SQLite Database           |
  +----------------------------------+

          Gemini API
              ^
              |
       +--------------+
       | Gemini       |
       | Model API    |
       +--------------+
```

### Architectural Layers

**1. Presentation Layer**

React components provide the user interface and display experiment results.

**2. API Layer**

FastAPI routers expose endpoints for experiment management, model execution, comparisons, and analytics.

**3. Service Layer**

Contains business logic and coordinates the application workflow.

**4. Repository Layer**

Handles database operations and separates data access from business logic.

**5. Data Layer**

SQLAlchemy ORM manages relational database entities.

**6. External AI Layer**

The Gemini service communicates with Google's generative AI API.

---

# 🛠️ Technology Stack

## Backend

| Technology | Purpose |
|---|---|
| Python | Primary backend language |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| SQLAlchemy | ORM and database operations |
| Pydantic | Request and response validation |
| Pydantic Settings | Environment configuration |
| Python-dotenv | Environment variable loading |
| HTTPX | HTTP communication |
| NumPy | Numerical operations |
| Scikit-learn | TF-IDF and cosine similarity |
| Pytest | Backend testing |

## AI and Machine Learning

| Technology | Purpose |
|---|---|
| Google Gemini API | Generative AI inference |
| Gemini Models | Response generation |
| TF-IDF | Text representation |
| Cosine Similarity | Response comparison |
| Heuristic Evaluation | Lightweight output analysis |

## Frontend

| Technology | Purpose |
|---|---|
| React | Component-based UI |
| Vite | Frontend development and build |
| Tailwind CSS | Styling |
| Recharts | Data visualization |
| Axios | HTTP communication |
| React Router | Application navigation |
| Lucide React | Icon library |

## Database and Development

| Technology | Purpose |
|---|---|
| SQLite | Persistent relational storage |
| SQLAlchemy ORM | Database abstraction |
| Git | Version control |
| GitHub | Source code hosting |
| Docker Compose | Optional container orchestration |

---

# 📂 Project Directory Structure

```text
genai-behavior-lab/
│
├── README.md
├── .gitignore
├── .env.example
├── docker-compose.yml
│
├── backend/
│   ├── requirements.txt
│   ├── main.py
│   ├── run.sh
│   │
│   ├── app/
│   │   ├── __init__.py
│   │   │
│   │   ├── core/
│   │   │   ├── __init__.py
│   │   │   ├── config.py
│   │   │   ├── database.py
│   │   │   └── security.py
│   │   │
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── experiment.py
│   │   │   ├── prompt.py
│   │   │   ├── response.py
│   │   │   ├── model_config.py
│   │   │   └── evaluation.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   ├── experiment_schema.py
│   │   │   ├── prompt_schema.py
│   │   │   ├── response_schema.py
│   │   │   ├── model_config_schema.py
│   │   │   ├── evaluation_schema.py
│   │   │   └── analytics_schema.py
│   │   │
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── experiment_router.py
│   │   │   ├── prompt_router.py
│   │   │   ├── run_router.py
│   │   │   ├── comparison_router.py
│   │   │   ├── analytics_router.py
│   │   │   └── health_router.py
│   │   │
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gemini_service.py
│   │   │   ├── prompt_builder_service.py
│   │   │   ├── experiment_service.py
│   │   │   ├── comparison_service.py
│   │   │   ├── evaluation_service.py
│   │   │   └── analytics_service.py
│   │   │
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   ├── experiment_repo.py
│   │   │   ├── prompt_repo.py
│   │   │   ├── response_repo.py
│   │   │   └── evaluation_repo.py
│   │   │
│   │   ├── utils/
│   │   │   ├── __init__.py
│   │   │   ├── prompt_templates.py
│   │   │   ├── token_estimator.py
│   │   │   ├── similarity.py
│   │   │   └── logger.py
│   │   │
│   │   └── seed/
│   │       ├── __init__.py
│   │       └── seed_data.py
│   │
│   ├── database/
│   │   ├── __init__.py
│   │   ├── schema.sql
│   │   ├── migrations/
│   │   └── behavior_lab.db
│   │
│   └── tests/
│       ├── __init__.py
│       ├── test_gemini_service.py
│       ├── test_experiment_api.py
│       ├── test_comparison.py
│       └── test_analytics.py
│
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── index.html
│   │
│   └── src/
│       ├── main.jsx
│       ├── App.jsx
│       ├── index.css
│       │
│       ├── api/
│       ├── context/
│       ├── hooks/
│       ├── routes/
│       ├── pages/
│       ├── components/
│       ├── utils/
│       └── assets/
│
└── docs/
    ├── API_DOCUMENTATION.md
    ├── DATABASE_SCHEMA.md
    ├── SETUP_GUIDE.md
    └── PROJECT_REPORT.md
```

Each directory has a dedicated responsibility to maintain separation of concerns and simplify future development.

---

# ⚙️ How the Application Works

The general execution workflow is:

1. The user creates a new experiment.
2. The user selects a task category.
3. The user provides a question or instruction.
4. The user selects the required context.
5. The user chooses one or more prompt structures.
6. The application generates prompt variations.
7. The user configures Gemini generation parameters.
8. FastAPI sends the configured prompts to Gemini.
9. The Gemini API generates responses.
10. The backend records response content and execution metrics.
11. The evaluation service calculates heuristic metrics.
12. The comparison service analyzes the responses.
13. The frontend displays results and visualizations.
14. Experiment records remain available in SQLite.

### Execution Workflow

```text
Create Experiment
       |
       v
Select Task Type
       |
       v
Select Context
       |
       v
Choose Prompt Strategy
       |
       v
Configure Gemini Model
       |
       v
Generate Prompt Variants
       |
       v
Execute Gemini Requests
       |
       v
Store Responses in SQLite
       |
       v
Calculate Evaluation Metrics
       |
       v
Compare Model Outputs
       |
       v
Display Analytics Dashboard
```

---

# 📝 Prompt Engineering Laboratory

Prompt engineering is one of the central components of this project.

The prompt builder service constructs different prompt formats using a shared task input.

### Zero-Shot Prompting

A direct instruction without examples.

Example:

```text
Explain the concept of neural networks
in simple language.

Provide a clear and concise explanation.
```

### Few-Shot Prompting

Provides example inputs and outputs before the actual task.

Example:

```text
You are a helpful educational assistant.

Example 1:
Question: What is AI?
Answer: AI enables machines to perform tasks
that normally require human intelligence.

Example 2:
Question: What is ML?
Answer: ML enables systems to learn patterns
from data.

Now answer:

Question: What is Deep Learning?
```

### Chain-of-Thought-Style Prompting

Encourages the model to produce structured reasoning or a concise explanation.

Example:

```text
Analyze the problem carefully.

Break the solution into logical stages.
Explain the important steps and assumptions.
Provide the final answer clearly.

Problem:
Explain how gradient descent works.
```

The application does not require disclosure of private internal reasoning. It can evaluate the model's visible explanations and structured solution summaries.

### Role-Based Prompting

Assigns a role to the model.

Example:

```text
You are a senior machine learning engineer.

Explain gradient descent to a junior developer.

Include:
1. Definition
2. Working principle
3. Mathematical intuition
4. Practical applications
```

---

# 📊 Experimental Evaluation Framework

The application uses several lightweight evaluation methods.

## 1. Response Similarity

TF-IDF vectorization converts generated responses into numerical feature representations.

Cosine similarity measures the similarity between two response vectors.

\[
Similarity(A,B)=
\frac{A \cdot B}{\|A\|\|B\|}
\]

Interpretation:

- Score near 1: High lexical similarity.
- Score near 0: Low lexical similarity.

A low similarity score does not necessarily mean a response is incorrect. Different wording can express the same meaning.

## 2. Keyword Relevance

Measures the overlap between important task keywords and generated response terms.

\[
Relevance =
\frac{|K_q \cap K_r|}
{|K_q|}
\]

Where:

- \(K_q\) represents extracted query keywords.
- \(K_r\) represents response keywords.

## 3. Coherence Heuristic

Uses simple text characteristics such as:

- Sentence count.
- Average sentence length.
- Empty or incomplete response detection.
- Basic structural indicators.

This is a heuristic indicator and should not be interpreted as a validated linguistic coherence score.

## 4. Response Length

Measures the generated response length.

```python
response_length = len(response_text)
```

## 5. Latency Measurement

Measures the elapsed time during an API request.

```python
import time

start_time = time.perf_counter()

# Execute Gemini API request

end_time = time.perf_counter()

latency_ms = (end_time - start_time) * 1000
```

## 6. Token Estimation

The application can estimate token usage using a lightweight approximation or provider-reported usage metadata when available.

Estimated counts must be distinguished from actual provider-reported token counts.

---

# ⚡ Model Configuration and Parameter Analysis

The platform provides an experimental configuration interface.

### Temperature

Temperature influences the randomness of generated outputs.

Typical experimental values:

| Temperature | Experimental Purpose |
|---|---|
| 0.0 | Lower-variability generation |
| 0.2 | Conservative responses |
| 0.5 | Balanced generation |
| 0.7 | More varied responses |
| 1.0 | Higher generation variability |

Actual behavior depends on the model and API implementation.

### Top-p

Top-p controls nucleus sampling.

The model selects tokens from a probability distribution whose cumulative probability reaches the configured threshold.

### Maximum Output Tokens

Controls the maximum output length permitted for a generation request.

### Model Variants

The backend should support model identifiers configured for the available Gemini API.

Model names should be configurable rather than hardcoded, because provider model availability and API compatibility can change.

---

# 📈 Analytics and Visualization

The analytics dashboard transforms experiment records into understandable visual insights.

### Dashboard Statistics

| Metric | Description |
|---|---|
| Total Experiments | Number of experiments created |
| Total Runs | Number of completed model executions |
| Average Latency | Average generation time |
| Average Similarity | Average response similarity |
| Token Usage | Estimated or provider-reported token consumption |
| Task Distribution | Number of experiments per task |
| Prompt Distribution | Usage of each prompt structure |

### Visualization Components

**Prompt Structure Chart**

Compares execution statistics across zero-shot, few-shot, chain-of-thought-style, and role-based prompts.

**Context Length Chart**

Visualizes response characteristics across different context sizes.

**Task Type Chart**

Displays the distribution of experimental tasks.

**Latency Chart**

Compares generation latency across configurations.

**Token Usage Chart**

Visualizes token consumption across tasks and experiments.

**Behavior Heatmap**

Displays a task-type versus prompt-structure matrix.

### Sample Analytics Interpretation

An experiment may reveal:

- Few-shot prompts generate longer responses than zero-shot prompts.
- Long contextual inputs increase total processing time.
- Role-based instructions change response formatting.
- Temperature changes output variability.
- Different tasks exhibit different latency patterns.

These are possible observations, not predetermined experimental findings. Actual conclusions should be derived from recorded runs.

---

# 🗄️ Database Architecture

The project uses SQLite with SQLAlchemy ORM.

Five primary tables maintain experiment data.

## 1. Experiments

Stores experiment metadata.

| Column | Description |
|---|---|
| id | Primary key |
| name | Experiment name |
| description | Experiment description |
| task_type | Task category |
| context_type | Context configuration |
| status | Execution status |
| created_at | Creation timestamp |

## 2. Prompts

Stores generated prompt variants.

| Column | Description |
|---|---|
| id | Primary key |
| experiment_id | Associated experiment |
| structure_type | Prompt strategy |
| prompt_text | Complete prompt |
| created_at | Creation timestamp |

## 3. Model Configurations

Stores model-generation settings.

| Column | Description |
|---|---|
| id | Primary key |
| model_name | Gemini model identifier |
| temperature | Generation temperature |
| top_p | Nucleus sampling value |
| max_tokens | Output token limit |

## 4. Responses

Stores generated model outputs.

| Column | Description |
|---|---|
| id | Primary key |
| prompt_id | Associated prompt |
| config_id | Associated model configuration |
| response_text | Generated response |
| latency_ms | Generation latency |
| token_count | Token usage |
| created_at | Response timestamp |

## 5. Evaluations

Stores evaluation results.

| Column | Description |
|---|---|
| id | Primary key |
| response_id | Associated response |
| coherence_score | Heuristic coherence indicator |
| relevance_score | Keyword relevance |
| similarity_score | Similarity measurement |
| notes | Additional evaluation notes |

### Database Relationships

```text
Experiment
    |
    | 1:N
    v
  Prompt
    |
    | 1:N
    v
 Response
    |
    | 1:1 or 1:N
    v
Evaluation

ModelConfig
    |
    | 1:N
    v
 Response
```

The actual SQLAlchemy relationship constraints should match the application's chosen evaluation and configuration reuse strategy.

---

# 🔌 Backend API Documentation

Base URL:

```text
http://localhost:8000/api
```

## Health Check

**GET /health**

Checks backend availability.

Example response:

```json
{
  "status": "healthy",
  "service": "GenAI Behavior Lab"
}
```

## Experiment Management

**POST /experiments**

Creates a new experiment.

Example request:

```json
{
  "name": "Prompt Structure Analysis",
  "description": "Compare four prompting strategies",
  "task_type": "question_answering",
  "context_type": "short"
}
```

**GET /experiments**

Returns the list of experiments.

**GET /experiments/{id}**

Returns experiment details, including prompts and generated responses.

## Experiment Execution

**POST /experiments/{id}/run**

Executes the selected experiment.

The backend:

1. Generates prompt variants.
2. Executes Gemini requests.
3. Measures execution latency.
4. Stores generated responses.
5. Calculates evaluation metrics.
6. Returns execution results.

## Response Comparison

**POST /compare**

Compares two or more generated responses.

Example request:

```json
{
  "response_ids": [1, 2, 3]
}
```

Example response:

```json
{
  "comparison": [
    {
      "response_id": 1,
      "similarity_score": 0.85,
      "response_length": 450,
      "latency_ms": 1200
    }
  ]
}
```

The values above are illustrative only.

## Analytics

**GET /analytics/summary**

Returns overall dashboard statistics.

**GET /analytics/by-structure**

Returns prompt-structure analytics.

**GET /analytics/by-task**

Returns task-category analytics.

For interactive API exploration, visit:

```text
http://localhost:8000/docs
```

---

# 💻 Installation and Setup

## Prerequisites

Install the following tools:

| Requirement | Version |
|---|---|
| Python | 3.11 or newer |
| Node.js | 20 or newer |
| npm | Compatible with Node.js |
| Git | Latest stable version |
| Google Gemini API Key | Required |

No dedicated GPU is required.

The application uses a hosted Gemini API for AI inference. Local CPU resources are used for running the backend, frontend, database, and lightweight evaluation operations.

## Step 1: Clone the Repository

```bash
git clone https://github.com/vishakha2121/llm-prompt-observatory.git

cd llm-prompt-observatory
```

## Step 2: Backend Setup

Navigate to the backend directory.

```bash
cd backend
```

Create a virtual environment.

```bash
python -m venv venv
```

Activate it on Windows PowerShell.

```powershell
.\venv\Scripts\Activate.ps1
```

Alternatively, use Windows CMD.

```cmd
venv\Scripts\activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

## Step 3: Configure Gemini API

Generate an API key through Google AI Studio:

https://aistudio.google.com/app/apikey

Create a `.env` file in the backend directory.

```env
GEMINI_API_KEY=your_gemini_api_key
DATABASE_URL=sqlite:///./database/behavior_lab.db
```

Never upload your actual API key to GitHub.

## Step 4: Initialize the Database

Run the database initialization process configured in the backend application.

For example:

```bash
python -c "from app.core.database import Base, engine; Base.metadata.create_all(bind=engine)"
```

This command assumes the database module exposes `Base` and `engine` and that all ORM models are imported before table creation.

Run the seed script if sample data is configured.

```bash
python -m app.seed.seed_data
```

## Step 5: Start Backend

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Backend:

```text
http://localhost:8000
```

Swagger documentation:

```text
http://localhost:8000/docs
```

## Step 6: Frontend Setup

Open another terminal.

Navigate to the frontend directory.

```bash
cd frontend
```

Install dependencies.

```bash
npm install
```

Create a frontend `.env` file.

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

Start the development server.

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

# 🔐 Environment Configuration

Backend environment variables:

| Variable | Description |
|---|---|
| GEMINI_API_KEY | Google Gemini API key |
| DATABASE_URL | SQLite connection URL |

Frontend environment variables:

| Variable | Description |
|---|---|
| VITE_API_BASE_URL | Backend API base URL |

Example root `.env.example`:

```env
GEMINI_API_KEY=your_api_key_here
DATABASE_URL=sqlite:///./database/behavior_lab.db
VITE_API_BASE_URL=http://localhost:8000/api
```

Keep production secrets outside the source repository.

---

# 🧪 Example Experiments

The following examples demonstrate how the platform can be used.

## Experiment 1: Prompt Structure Comparison

Objective:

Determine how prompt structure influences generated explanations.

Task:

Explain the concept of artificial neural networks.

Configurations:

- Zero-shot.
- Few-shot.
- Chain-of-thought-style.
- Role-based.

Measurements:

- Response length.
- Similarity.
- Latency.
- Keyword relevance.

Expected analysis:

Compare the formatting, coverage, and length of the generated explanations.

## Experiment 2: Context Influence Analysis

Objective:

Investigate how context affects response generation.

Task:

Answer a question using supplied background information.

Configurations:

- No context.
- Short context.
- Long context.
- Irrelevant context.

Measurements:

- Response length.
- Latency.
- Keyword overlap.
- Similarity.

Expected analysis:

Investigate whether the supplied context changes the generated answer and whether irrelevant information affects its relevance.

## Experiment 3: Temperature Analysis

Objective:

Investigate the effect of temperature on response variability.

Task:

Generate a creative description of a futuristic city.

Configurations:

- Temperature 0.0.
- Temperature 0.3.
- Temperature 0.7.
- Temperature 1.0.

Measurements:

- Response length.
- Similarity between outputs.
- Generation latency.
- Output diversity.

Expected analysis:

Compare how generation variability changes under different temperature settings.

## Experiment 4: Multi-Task Behavior Analysis

Objective:

Compare model behavior across task categories.

Tasks:

- Summarization.
- Translation.
- Question answering.
- Code generation.
- Creative writing.

Measurements:

- Average latency.
- Output length.
- Token consumption.
- Evaluation indicators.

Expected analysis:

Identify task categories with different generation characteristics.

---

# 🧫 Testing

The backend uses Pytest.

Run all backend tests:

```bash
pytest -v
```

Run an individual test:

```bash
pytest tests/test_gemini_service.py -v
```

Run API tests:

```bash
pytest tests/test_experiment_api.py -v
```

Run comparison tests:

```bash
pytest tests/test_comparison.py -v
```

### Recommended Testing Areas

- Experiment creation.
- Experiment retrieval.
- Prompt generation.
- Gemini API error handling.
- Response persistence.
- Similarity calculations.
- Evaluation calculations.
- Analytics aggregation.
- Invalid request validation.
- API error responses.

For automated tests, mock Gemini API responses wherever possible to avoid unnecessary API calls and rate-limit consumption.

---

# ⚡ Performance and Optimization

The project is designed to operate on standard CPU-based development machines.

### Backend Optimization

- Use asynchronous API endpoints where appropriate.
- Avoid blocking the event loop with synchronous operations.
- Implement controlled retries.
- Use request timeouts.
- Reuse database sessions correctly.
- Avoid unnecessary database queries.
- Add pagination for experiment history.

### Gemini API Optimization

- Use appropriate model variants.
- Control maximum output tokens.
- Avoid unnecessary duplicate requests.
- Cache reusable results where appropriate.
- Respect provider quotas and rate limits.
- Implement exponential backoff with jitter for retryable errors.

### Frontend Optimization

- Reuse React components.
- Use loading skeletons.
- Minimize unnecessary rendering.
- Lazy-load pages when appropriate.
- Optimize chart data.
- Handle API errors gracefully.

### Database Optimization

- Add indexes to frequently queried columns.
- Use efficient SQLAlchemy queries.
- Avoid loading unnecessary historical records.
- Maintain database backups.

---

# 🔒 Security Considerations

Security is an important part of the application architecture.

The following practices should be followed:

1. Store Gemini API credentials in environment variables.
2. Never expose API keys in frontend code.
3. Exclude `.env` files from Git.
4. Validate all incoming API requests.
5. Restrict CORS origins to trusted frontend domains.
6. Set reasonable API request timeouts.
7. Avoid logging sensitive user inputs.
8. Handle external API errors without exposing secrets.
9. Validate user-provided prompt and context sizes.
10. Apply request limits before production deployment.

The current practice-level application does not implement user authentication or multi-tenant access control.

---

# ⚠️ Limitations

The current version is designed primarily for experimentation and learning.

Known limitations include:

- Gemini API availability and quotas depend on the selected model and account.
- Evaluation scores use lightweight heuristics.
- TF-IDF similarity measures lexical similarity rather than complete semantic equivalence.
- Token estimates may differ from actual provider usage.
- Temperature and top-p behavior can vary across models.
- SQLite is suitable for lightweight local experimentation but may not be ideal for high-concurrency production workloads.
- No actual model fine-tuning or weight updates are performed.
- Results can vary between repeated model executions.
- The application does not independently guarantee factual correctness.

These limitations provide opportunities for future research and development.

---

# 🔮 Future Enhancements

The platform can be extended into a more comprehensive LLM experimentation and evaluation framework.

### 1. Multi-Model Support

Integrate additional providers such as:

- OpenAI.
- Anthropic.
- Google Gemini.
- Meta Llama through supported hosted inference providers.
- Mistral AI.

### 2. Advanced Evaluation Framework

Introduce:

- RAGAS.
- BERTScore.
- BLEU.
- ROUGE.
- Semantic similarity.
- LLM-as-a-judge evaluation.
- Human evaluation workflows.

### 3. Experiment Reproducibility

Introduce:

- Experiment versioning.
- Configuration snapshots.
- Prompt version history.
- Repeated trial execution.
- Statistical aggregation.
- Exportable experiment reports.

### 4. Advanced Analytics

Add:

- Statistical significance testing.
- Confidence intervals.
- Distribution analysis.
- Response diversity analysis.
- Correlation between prompt parameters and output metrics.

### 5. Dataset-Based Experiments

Allow users to upload datasets and execute prompt experiments across multiple examples.

### 6. Advanced Prompt Management

Introduce:

- Prompt templates.
- Prompt version control.
- Reusable prompt libraries.
- Prompt optimization suggestions.
- Prompt evaluation pipelines.

### 7. Production Infrastructure

Potential improvements:

- PostgreSQL.
- Redis caching.
- Celery or background task processing.
- Docker deployment.
- Authentication and authorization.
- Cloud hosting.
- CI/CD automation.
- Monitoring and observability.

### 8. Exportable Reports

Allow experiment results to be exported as:

- CSV.
- JSON.
- PDF.
- Excel.

---

# 🎓 Learning Outcomes

This project demonstrates practical understanding of several important areas in modern AI engineering.

### Generative AI

- Large Language Model integration.
- Gemini API integration.
- Prompt engineering.
- Context engineering.
- Inference-time parameter configuration.
- Model output analysis.

### Machine Learning

- TF-IDF vectorization.
- Cosine similarity.
- Text feature extraction.
- Heuristic evaluation.
- Numerical analysis.

### Backend Engineering

- FastAPI application development.
- REST API design.
- Layered architecture.
- SQLAlchemy ORM.
- Pydantic validation.
- Asynchronous programming.
- Error handling and retry mechanisms.

### Frontend Engineering

- React development.
- Component-based architecture.
- API integration.
- State management.
- Responsive UI design.
- Interactive data visualization.

### Software Engineering

- Database modeling.
- Modular project organization.
- Unit testing.
- Integration testing.
- Environment configuration.
- Git and GitHub workflows.
- Technical documentation.

---

# 🌍 Use Cases

The platform can be useful in several scenarios.

**AI Research and Learning**

Understand how prompt structures and contextual inputs influence generative AI behavior.

**Prompt Engineering**

Evaluate alternative prompt formulations before using them in real applications.

**LLM Application Development**

Investigate generation parameters and response characteristics during application development.

**AI Quality Analysis**

Compare outputs and identify potential differences in relevance, structure, and consistency.

**Educational Demonstrations**

Demonstrate prompt engineering and model behavior through reproducible experiments.

**AI Product Development**

Create a foundation for evaluating model configurations before integrating them into larger AI products.

---

# 🛠️ Troubleshooting

## 1. Gemini API Authentication Error

Possible reasons:

- Invalid API key.
- Missing environment variable.
- API access restrictions.
- Incorrect model identifier.

Solution:

Verify the backend `.env` file and ensure the configured model is supported by the API.

## 2. Backend Connection Error

Check whether FastAPI is running:

```text
http://localhost:8000/health
```

Also verify that the frontend API base URL is correct.

## 3. CORS Error

Configure FastAPI CORS middleware with the frontend origin:

```python
allow_origins=[
    "http://localhost:5173"
]
```

## 4. Database Error

Check:

- Database directory exists.
- SQLite connection URL is correct.
- ORM models are imported.
- Database tables are initialized.

## 5. Rate Limit Error

Reduce request frequency and implement exponential backoff with jitter.

Do not assume a fixed free-tier requests-per-minute limit; check the current quota for the selected Gemini model and account.

## 6. Frontend Dependency Error

Run:

```bash
npm install
```

Then restart the Vite development server.

---

# 🤝 Contributing

Contributions and suggestions are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update relevant tests.
5. Verify that the application runs correctly.
6. Submit a pull request.

Example:

```bash
git checkout -b feature/advanced-evaluation

git add .

git commit -m "Add advanced response evaluation"

git push origin feature/advanced-evaluation
```

---

# 📜 License

This project is licensed under the MIT License.

You are free to use, modify, and distribute the project according to the terms of the license.

---

# 👩‍💻 Author

**Vishakha Vinod Katmore**

Generative AI / Machine Learning Engineer

### Areas of Interest

- Generative AI
- Large Language Models
- Retrieval-Augmented Generation (RAG)
- Agentic AI
- Multi-Agent Systems
- Prompt Engineering
- Machine Learning
- Python Backend Development
- Full-Stack AI Applications

### Connect With Me

- **GitHub:** [vishakha2121](https://github.com/vishakha2121)
- **LinkedIn:** [Vishakha Katmore](https://www.linkedin.com/in/vishakha-katmore-402780278/)

---

<p align="center">

  **Generative AI Model Behavior Laboratory**

  *Experiment. Evaluate. Understand. Improve.*

  Built to explore the science behind generative AI behavior.

</p>

---

**If you find this project useful, consider giving the repository a star!** ⭐