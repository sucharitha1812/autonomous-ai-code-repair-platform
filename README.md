# 🤖 Autonomous AI Code Repair Platform

<p>
  <img src="https://img.shields.io/badge/AI-Multi--Agent-blue" />
  <img src="https://img.shields.io/badge/Framework-LangGraph-purple" />
  <img src="https://img.shields.io/badge/Validation-Docker-green" />
  <img src="https://img.shields.io/badge/LLM-LiteLLM-black" />
  <img src="https://img.shields.io/badge/Language-Python-yellow" />
  <img src="https://img.shields.io/badge/Testing-pytest%20%7C%20Ruff%20%7C%20Mypy-red" />
  <img src="https://img.shields.io/badge/API-GitHub%20%7C%20PyGithub-black" />
  <img src="https://img.shields.io/badge/State-SQLite%20Checkpointing-green" />
</p>

---

## 🚀 Building an Autonomous Multi-Agent AI Code Repair System

This project presents a production-grade autonomous AI code repair platform that transforms GitHub issues into validated code patches using a stateful multi-agent workflow powered by LangGraph, Docker sandbox validation, deterministic tooling, and LLM-based reasoning.

The system automates the complete repair lifecycle:

1. Ingest GitHub issue context
2. Research repository structure and symbols
3. Plan minimal code fixes
4. Generate structured search-replace patches
5. Validate patches in isolated Docker sandboxes
6. Retry using structured validation feedback
7. Optionally generate pull requests

Unlike traditional prompt-chain systems, this platform uses a persistent stateful graph workflow with typed graph state, conditional routing, retry loops, SQLite checkpointing, and deterministic execution boundaries.

---

## 🎬 Demo

### Architecture — Graph State & Retry Loop

![GraphState with patch agent, validation node, Docker pytest+ruff+mypy, retry loop, PR/dry-run vs human review](docs/readme-graph-state-retry.png)

### Terminal — Pipeline Execution

![Terminal: Starting multi-agent code repair through completed validation node](docs/demo-pipeline.png)

### Terminal — Validation Summary

![Terminal: validation summary with pytest, Ruff, Mypy, retries, and success status](docs/demo-validation.png)

For end-to-end benchmark details and run logs, see [`RESULTS.md`](RESULTS.md).

---

## 🎯 Why This Project Matters

Modern software repositories generate large volumes of bug reports, regressions, and maintenance issues.

Manual debugging workflows are:
- time-consuming
- repetitive
- expensive
- difficult to scale

Most current AI coding systems:
- rely heavily on single-shot prompting
- lack deterministic validation
- fail during patch application
- struggle with reproducibility
- do not maintain state across retries

This project addresses those limitations through:

```text
GitHub Issue
    ↓
Multi-Agent Reasoning
    ↓
Structured Search/Replace Patching
    ↓
Docker Validation
    ↓
Retry Feedback Loop
    ↓
Validated Patch / PR
```

The system demonstrates how autonomous AI agents can safely assist real-world software engineering workflows.

---

## 📊 Project Snapshot

- **Project Type:** Autonomous AI Engineering System
- **Architecture:** Multi-Agent LangGraph Workflow
- **Primary Goal:** Automated Code Repair
- **Validation Environment:** Docker Sandbox
- **State Management:** SQLite Checkpointing
- **Patch Strategy:** Search-Replace Patching
- **LLM Framework:** LiteLLM
- **Language:** Python
- **Code Validation:** pytest + Ruff + Mypy
- **Integrations:** GitHub API, PyGithub, Docker SDK
- **Workflow Type:** Stateful Graph Execution
- **Benchmark Evidence:** `RESULTS.md`

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[GitHub Issue URL] --> B[Ingestion Node<br/>pins base_commit_sha]
    B --> C[Research Agent<br/>GitHub Search + tree-sitter]
    C --> D[Planning Agent<br/>risk + ambiguity flags]
    D -->|high risk + ambiguous| H[Human Review]
    D --> E[Patch Agent<br/>fetches file content at pinned SHA<br/>generates search/replace blocks]
    E --> F[Validation Node<br/>git clone → apply → Docker sandbox<br/>pytest + Ruff + Mypy]
    F -->|tests pass| G[PR Node / Dry-Run]
    F -->|tests fail, retries remain| E
    F -->|retries exhausted| H
    G --> I[GitHub Pull Request]
```

---

## 🔬 Core Workflow

### 1. Ingestion Layer

The pipeline begins by:
- parsing GitHub issue URLs
- retrieving issue metadata
- pinning repository revisions using `base_commit_sha`

This ensures deterministic execution against fixed repository states.

### 2. Research Agent

The research node combines:
- GitHub Search API
- repository traversal
- tree-sitter symbol extraction
- LLM reasoning

This enables accurate localization of candidate files and functions.

### 3. Planning Agent

The planning node:
- evaluates issue complexity
- estimates repair risk
- detects ambiguity
- determines whether human escalation is required

High-risk issues can route directly to human review.

### 4. Patch Agent

The patch agent:
- fetches file snapshots from pinned commits
- generates structured `search` / `replace` blocks
- avoids fragile unified-diff hallucinations
- creates deterministic patch structures

The platform intentionally avoids traditional diff generation because unified diffs frequently fail on historical SHAs due to hallucinated context lines.

### 5. Validation Layer

Generated patches are validated inside resource-constrained Docker sandboxes.

Validation includes:
- pytest execution
- Ruff linting
- Mypy type checking
- structured stderr capture
- deterministic patch application

### 6. Retry Loop

If validation fails:
- structured stderr feedback is stored in graph state
- retry count increments
- patch agent receives exact validation failure context
- revised patches are generated automatically

This creates a true stateful autonomous repair workflow instead of a stateless prompt chain.

---

## 🧩 Node Responsibilities

| Node | Type | Role |
|---|---|---|
| **Ingestion** | Deterministic | Parses issue URL, fetches metadata, and pins `base_commit_sha` to a fixed revision |
| **Research** | LLM + tools | Suggests candidate files using GitHub Search API, file content, and tree-sitter symbols |
| **Planning** | LLM | Produces fix strategy, risk level, ambiguity flags, and human-review routing |
| **Patch** | LLM | Fetches file content at pinned SHA and generates `file_changes` with path, search, and replace blocks |
| **Validation** | Deterministic | Clones repo at pinned SHA, applies changes, and runs pytest, Ruff, and Mypy inside Docker |
| **PR / Dry-run** | Deterministic | Opens pull request or prints patch summary without side effects |
| **Human Review** | Terminal | Escalates when retries are exhausted or ambiguity is high |

---

## 🧾 GraphState Schema

All inter-node data flows through a single `GraphState` structure. Agent outputs use Pydantic models, and `as_model()` rehydrates plain dictionaries after SQLite checkpoint round trips.

```text
GraphState
├── issue_url: str
├── dry_run: bool
├── base_commit_sha_override: str | None
├── issue_context: IssueContext | None
├── research_output: ResearchOutput | None
├── planning_output: PlanningOutput | None
├── patch_output: PatchOutput | None
│   └── file_changes: List[FileChange]
│       └── FileChange: path, search, replace, optional description
├── validation_output: ValidationOutput | None
├── pr_output: PROutput | None
├── retry_count: int
├── max_retries: int
├── error_message: str | None
└── final_status: str | None
```

Routing decisions read structured fields such as `tests_passed`, `retry_count`, and `final_status` rather than parsing free-form text.

---

## 🔁 Retry Loop Mechanism

```mermaid
sequenceDiagram
    participant P as Patch Agent
    participant S as GraphState
    participant V as Validation Node
    participant D as Docker Sandbox

    P->>S: write file_changes and tests_written
    S->>V: pass patch_output
    V->>D: clone @ base_commit_sha, apply patch, run pytest+ruff+mypy
    D-->>V: return test_exit_code, stderr, stdout
    V->>S: write validation_output and routing_decision

    alt tests_passed is true
        S-->>P: route to PR / Dry-run node
    else retry_count less than max_retries
        S-->>P: route back to Patch Agent with stderr context
    else retries exhausted
        S-->>P: route to Human Review
    end
```

The critical detail is that stderr from Docker is preserved as typed state. The patch agent receives the exact pytest output, lint errors, type-checking errors, or search-string failures before generating a revised patch.

---

## 📈 Demonstrated Results

Recorded benchmark runs include real GitHub issues from:
- `pallets/click#3277`
- `pallets/click#2811`

| Metric | click#3277 | click#2811 |
|---|---:|---:|
| Tests Passing | **1,436 passed** | **1,136 passed** |
| Lint Validation | Ruff clean | Ruff clean |
| Type Check | Mypy clean | Mypy clean |
| Retries Used | **0** | **0** |
| Wall Clock Time | ~1m 50s | ~2 min |
| Estimated Model Cost | ~$0.35 | ~$0.36 |
| Outcome | Success | Success |

Detailed logs, commands, and validation excerpts are available in [`RESULTS.md`](RESULTS.md).

---

## 🔎 Example Run

### Issue

```text
pallets/click#3277 — zsh completion parse error
```

### Pipeline Trace

```text
[ingestion]  → pinned base_commit_sha
[research]   → relevant files, symbols, confidence score
[planning]   → risk level, candidate files, test requirements
[patch]      → file_change blocks and tests_written
[validation] → pytest passing, Ruff clean, Mypy clean, retries: 0
[dry_run]    → patch summary printed, no PR opened
```

### Result

Validation completed successfully with:
- pytest passing
- Ruff clean
- Mypy clean
- zero retries

---

## ⚙️ Key Engineering Decisions

### Why LangGraph?

Repair systems are inherently stateful.

LangGraph enables:
- typed graph state
- conditional routing
- retry orchestration
- checkpoint persistence
- state recovery

### Why Search/Replace Instead of Unified Diffs?

Unified diffs often fail due to:
- hallucinated context lines
- historical SHA mismatches
- invalid patch offsets

Search-replace patching grounded in real repository snapshots produces more reliable deterministic application.

### Why Pydantic at Node Boundaries?

Pydantic keeps agent output contracts explicit. Checkpoint serialization stores plain dictionaries, and `as_model()` restores typed models so routing and node execution remain type-safe after resume.

### Why SQLite Checkpointing?

`SqliteSaver` persists checkpoints under `checkpoints/`, which is ignored by git. Reusing the same `thread_id` allows the workflow to resume after the last completed node instead of restarting from the beginning.

### Why Docker Sandboxing?

Untrusted generated code executes inside:
- isolated containers
- CPU-limited environments
- memory-constrained runtimes
- network-restricted sandboxes

This improves operational safety and reproducibility.

### Why LiteLLM?

LiteLLM provides one interface for multiple LLM providers and allows per-stage model overrides using:
- `RESEARCH_MODEL`
- `PLANNING_MODEL`
- `PATCH_MODEL`
- `LLM_MODEL`

### Why `base_commit_sha` Pinning?

Research, patch generation, and validation must all reference the same repository revision. Pinning prevents silent mismatch between what the model read and what Docker validated.

### Patch Hygiene with `tools/patch_sanity.py`

Fast deterministic patch checks catch risky patch shapes before validation, including:
- empty search strings
- no-op replacements
- forbidden direct edits under `tests/`

---

## 🧠 Tech Stack

- Python
- LangGraph
- LiteLLM
- PyGithub
- Docker SDK
- Pydantic
- SQLite
- tree-sitter
- pytest
- Ruff
- Mypy
- GitHub API

---

## 📂 Repository Structure

```text
autonomous-ai-code-repair-platform/
│
├── README.md
├── RESULTS.md
├── CLAUDE.md
├── pyproject.toml
├── requirements.txt
├── main.py
├── logging_config.py
├── .env.example
├── .gitignore
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── docker/
│   ├── Dockerfile.sandbox
│   └── entrypoint.sh
│
├── docs/
│   ├── demo-pipeline.png
│   ├── demo-validation.png
│   └── readme-graph-state-retry.png
│
├── evaluation/
│   ├── benchmark_issues.json
│   ├── benchmark_runner.py
│   ├── metrics.py
│   └── __init__.py
│
├── graph/
│   ├── edges.py
│   ├── graph_builder.py
│   ├── state.py
│   └── __init__.py
│
├── nodes/
│   ├── dry_run_node.py
│   ├── failed_node.py
│   ├── human_review_node.py
│   ├── ingestion.py
│   ├── patch_agent.py
│   ├── planning_agent.py
│   ├── pr_node.py
│   ├── research_agent.py
│   ├── validation_node.py
│   └── __init__.py
│
├── prompts/
│   ├── patch_prompt.py
│   ├── planning_prompt.py
│   └── research_prompt.py
│
├── tests/
│   ├── test_code_search.py
│   ├── test_docker_sandbox.py
│   ├── test_edges.py
│   ├── test_graph_integration.py
│   ├── test_ingestion.py
│   ├── test_metrics.py
│   └── test_patch_sanity.py
│
└── tools/
    ├── code_search.py
    ├── docker_sandbox.py
    ├── github_tools.py
    ├── patch_sanity.py
    ├── pr_template.py
    └── __init__.py
```

---

## ▶️ How to Run

### 1. Clone Repository

```bash
git clone <your-repository-url>
cd autonomous-ai-code-repair-platform
```

### 2. Create Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

```bash
cp .env.example .env
```

Set:
- `GITHUB_TOKEN`
- model provider API keys

### 5. Build Docker Sandbox

```bash
docker build -t autonomous-ai-sandbox:latest -f docker/Dockerfile.sandbox .
```

### 6. Run Repair Workflow

```bash
python main.py run --issue-url "https://github.com/owner/repo/issues/123"
```

### 7. Dry Run Mode

```bash
python main.py run --issue-url "https://github.com/owner/repo/issues/123" --dry-run
```

### 8. Benchmark Evaluation

```bash
python main.py evaluate --benchmark-file evaluation/benchmark_issues.json
```

---

## ⚡ Engineering Challenges Solved

### Patch Application Reliability
Replaced fragile unified diffs with deterministic search-replace patching.

### Stateful Retry Orchestration
Implemented graph-state-driven retry routing using structured validation feedback.

### Safe Autonomous Execution
Integrated isolated Docker validation environments with constrained execution policies.

### Repository State Consistency
Pinned repository snapshots using `base_commit_sha`.

### Deterministic Validation
Separated semantic reasoning from deterministic infrastructure operations.

---

## 💼 Research & Business Impact

- Demonstrates production-grade autonomous AI workflows
- Reduces manual debugging effort
- Enables scalable automated software maintenance
- Improves patch reproducibility
- Demonstrates safe AI-assisted engineering systems
- Bridges deterministic tooling with LLM reasoning
- Supports future autonomous DevOps workflows

---

## 🛠️ Skills Demonstrated

- Multi-Agent AI Systems
- LangGraph
- Autonomous AI Workflows
- Docker Sandboxing
- LLM Orchestration
- GitHub API Integration
- Stateful Graph Execution
- Retry Loop Engineering
- Deterministic Validation Systems
- Pydantic Modeling
- Software Automation
- AI Infrastructure Engineering
- CI Validation
- Benchmark Evaluation

---

## ⚠️ Limitations

- Large repositories increase validation latency
- LLM patch quality varies by issue complexity
- Multi-file architectural refactors remain difficult
- Sandbox execution introduces compute overhead
- Human escalation is still required for ambiguous fixes
- Python-focused tree-sitter extraction may require extension for broader language coverage

---

## 🔮 Future Improvements

- Parallel agent execution
- Semantic code retrieval with vector databases
- Automatic benchmark generation
- Reinforcement learning from validation feedback
- Distributed sandbox orchestration
- Multi-language repository support
- PR review summarization agents
- CI/CD integration workflows
- More robust human-in-the-loop approval checkpoints

---

## 📄 License

MIT License

---

## 👨‍💻 Author

Built by Sucharitha Reddy Gaddam

- GitHub: https://github.com/sucharitha1812

---

## ✅ Conclusion

This project demonstrates how stateful multi-agent AI systems can autonomously repair software issues using deterministic infrastructure, structured validation workflows, and iterative retry mechanisms.

By combining LangGraph orchestration, Docker sandbox validation, GitHub integrations, search-replace patching, typed graph state management, SQLite checkpointing, and benchmark-driven validation, the platform provides a strong example of production-grade autonomous AI engineering systems.
