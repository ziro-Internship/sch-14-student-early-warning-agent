
# SCH-14 · Student Early-Warning Agent

> An AI-powered early-warning agent designed to help teachers and school counsellors identify students who may need academic or behavioural support and enable timely, human-approved interventions.

Built in the **Ziro.digital 20-Day Agent Internship**.

**Developer:** Varshik Venkat Sai Vasupalli

**Domain:** Education Technology (EdTech)

**Project Status:** Day 1 — Development Environment Setup

## Project Overview

The Student Early-Warning Agent aims to help educational institutions identify early signs of student difficulties by analysing attendance, academic performance, homework completion and behavioural indicators.

The agent will assist teachers and counsellors in making informed decisions, recommending appropriate interventions and reducing repetitive manual monitoring.

## Who uses it

- Class teachers
- School counsellors
- Academic coordinators
- School administrators

These users often need to review multiple student records manually to identify students who require additional attention and support.

Full problem analysis and user stories will be documented in `PROBLEM.md`.

## What it does

### Planned Features

- Monitor student attendance records.
- Analyse academic marks and performance trends.
- Track homework completion.
- Review behavioural indicators.
- Identify students who may require additional support.
- Generate explainable early-warning alerts.
- Recommend personalised support interventions.
- Draft parent communication messages.
- Require counsellor approval before interventions or parent communication.

## How it works

The agent will use a LangGraph-based workflow to retrieve student records, analyse relevant indicators, identify potential concerns and recommend appropriate support actions.

Human approval will be mandatory before executing interventions or sending parent communications.

### Proposed Workflow

```text
START
  |
Retrieve Student Records
  |
Analyse Student Indicators
  |
Identify Support Needs
  |
Generate Recommendations
  |
Counsellor Review and Approval
  |
Execute Approved Action
  |
END
```

Only approved actions will be executed. Rejected actions will not proceed.

The detailed agent architecture, state management, tools and approval mechanisms will be developed in `DESIGN.md`.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Agent workflow orchestration |
| LangChain | LLM integration |
| FastAPI | Backend API development |
| Uvicorn | API server |
| Pydantic | Data validation |
| Faker | Synthetic data generation |
| PyYAML | Configuration management |
| Pytest | Automated testing |
| HTTPX | HTTP requests |
| Python-dotenv | Environment configuration |
| Docker | Containerisation and deployment |
| Git and GitHub | Version control |

## Run it

### Windows PowerShell Setup

Clone the repository:

```powershell
git clone https://github.com/ziro-Internship/sch-14-student-early-warning-agent.git
cd sch-14-student-early-warning-agent
```

Create a virtual environment:

```powershell
python -m venv .venv
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Verify the environment:

```powershell
python --version
python -m pip check
```

Verify core package imports:

```powershell
python -c "import langgraph, langchain, fastapi, pydantic, faker, pytest; print('Core package imports successful')"
```

### Environment Configuration

When model integration is required, create a local environment configuration file:

```powershell
Copy-Item .env.example .env
```

Configure the selected LLM provider and API key locally. Never commit credentials to GitHub.

### Application Commands

The following commands are intended for later development milestones and have not yet been validated:

```powershell
python scripts/generate_data.py --rows 200
python -m app.graph
uvicorn app.api:app --reload
```

## Tests and evals

Planned testing and evaluation commands:

```bash
pytest -q
python evals/run_evals.py
```

Application tests and evaluation scenarios will be developed during the corresponding internship milestones.

## Deploy

Planned Docker deployment:

```bash
docker compose up --build
```

**Live demo:** Coming soon

**Demo video:** Coming soon

## Repo map

| Path | What | Day |
|---|---|---|
| `README.md` | Project overview and environment setup | 1 |
| `PROBLEM.md` | Users, pain, user stories | 2 |
| `DATA_SCHEMA.md` | Tables, fields, sample rows | 3 |
| `scripts/generate_data.py`, `data/`, `DATA_CARD.md` | Synthetic data | 4 |
| `DESIGN.md` | Graph diagram, state, tools, approvals | 5 |
| `app/tools/` + `tests/` | Tools with tests | 6-7 |
| `app/prompts/`, `app/llm.py` | Prompts and model | 8 |
| `app/graph.py`, `app/state.py` | The agent graph | 9-11 |
| `app/api.py` | Channel / API | 12 |
| `EVALS.md`, `evals/` | Test conversations and pass rate | 14-15 |
| `Dockerfile`, `docker-compose.yml` | Deploy | 16 |
| `ADOPTION.md`, `config/client.yaml` | Adoption kit | 17 |

## Responsible AI and Rules

- Never commit `.env` files, API keys or confidential information.
- Use synthetic student data during development and testing.
- Protect student privacy and sensitive educational records.
- Never fabricate student records or academic information.
- Provide explainable recommendations based on available evidence.
- Avoid discriminatory, punitive or misleading student classifications.
- Require counsellor approval before interventions and parent communications.
- Support human decision-making rather than replace it.

## Development Progress

### Day 1 — Environment Setup

- [x] Cloned the assigned GitHub repository.
- [x] Configured the project in Visual Studio Code.
- [x] Created and activated a Python virtual environment.
- [x] Resolved the PowerShell script execution issue.
- [x] Upgraded pip.
- [x] Installed project dependencies.
- [x] Verified dependency consistency.
- [x] Verified core package imports.
- [x] Reviewed the starter repository structure.
- [x] Prepared project-specific README documentation.

### Verified Local Environment

| Component | Version / Result |
|---|---|
| Operating System | Windows |
| IDE | Visual Studio Code |
| Python | 3.14.1 |
| pip | 26.3.1 |
| LangGraph | 1.3.6 |
| LangChain | 1.7.1 |
| FastAPI | 0.170.8 |
| Dependency Check | Passed |
| Core Package Imports | Passed |

**Environment Note:** The local development environment uses Python 3.14.1, while the provided Dockerfile uses Python 3.12. Deployment compatibility will be verified during the deployment milestone.

## Expected Impact

- Earlier identification of students who need support.
- Reduced manual monitoring workload for teachers.
- Improved consistency in student support decisions.
- Timely and responsible communication with parents.
- Better coordination between teachers and counsellors.

The actual impact will be measured during evaluation and pilot testing.

**Current Status:** Day 1 development environment setup completed. Agent implementation is pending.
