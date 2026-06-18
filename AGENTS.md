# CodeReview Copilot Lab Instructions

## Project Summary

CodeReview Copilot Lab is a local developer tool for reviewing Git diffs. It reads changed files, runs static checks, detects risky code patterns, stores review results, exports Markdown reports, and serves a dashboard for reviewing previous runs and findings.

The project is intended to be deterministic first. LLM-generated summaries and external integrations are optional layers on top of rule-based review, static checks, and persisted evidence.

## Stack

- Python 3.11+
- FastAPI for the local API server
- Typer and Rich for the CLI
- SQLite for local persistence
- SQLModel or SQLAlchemy for database access
- Pydantic for typed data validation
- pytest for tests
- ruff for linting and formatting checks
- React, Vite, and TypeScript for the dashboard
- Recharts for dashboard visualizations

## Commands

Use these commands once the relevant project files exist:

```bash
python -m cli.codereview_lab review --repo . --base main
python -m app.api.main
pytest
ruff check .
ruff format --check .
```

Frontend commands, run from `frontend/` once the dashboard exists:

```bash
npm install
npm run dev
npm run lint
npm test
```

Before claiming completion, run:

```bash
pytest
ruff check .
```

If formatting is part of the change, also run:

```bash
ruff format --check .
```

## Directory Layout

Planned repository layout:

```text
.
├── AGENTS.md
├── README.md
├── pyproject.toml
├── app/
│   ├── api/
│   │   ├── main.py
│   │   └── routes_reviews.py
│   ├── core/
│   │   ├── config.py
│   │   ├── db.py
│   │   ├── git_diff.py
│   │   ├── risk_rules.py
│   │   └── severity.py
│   ├── models/
│   │   ├── finding.py
│   │   └── review.py
│   └── services/
│       ├── llm_reviewer.py
│       ├── report_writer.py
│       ├── review_runner.py
│       └── static_checks.py
├── cli/
│   └── codereview_lab.py
├── frontend/
│   └── src/
├── examples/
│   ├── review_rules/
│   └── sample_repo/
└── tests/
```

## Coding Conventions

- Prefer small, focused modules with explicit inputs and return values.
- Keep deterministic review logic separate from optional LLM summarization.
- Keep CLI orchestration thin; core review behavior belongs in `app/services/` and `app/core/`.
- Use typed Pydantic or ORM models for persisted review data and API payloads.
- Use pathlib for filesystem paths.
- Use subprocess carefully with explicit argument lists, timeouts, and captured output.
- Avoid global mutable state except for well-scoped app configuration.
- Write tests for behavior, not implementation details.
- Keep user-facing CLI output clear, concise, and actionable.
- Do not introduce broad refactors while implementing a narrow feature.

## Review-Quality Rules

- A review run must clearly report changed files, static check status, findings, and next steps.
- Never mark a review as passing if tests fail.
- Static check failures must be preserved in the review result.
- Findings must include enough evidence for a developer to act without guessing.
- Risk rules should minimize false positives and include rationale when they flag code.
- Every bug fix must include or update tests.
- Prefer deterministic rules for security and quality checks before adding LLM summaries.
- LLM output, when added, must not overwrite deterministic findings or test results.
- Reports should distinguish errors, warnings, skipped checks, and passing checks.

## Security Rules

- Never read, print, summarize, or expose `.env` files.
- Never hardcode API keys, tokens, credentials, or secrets.
- Do not log secrets or full environment dumps.
- Treat token-like strings, private keys, and credential patterns as high-risk unless clearly safe test fixtures.
- Security findings must include file, line, severity, and rationale.
- Do not send repository contents to external services unless the user explicitly enables that behavior.
- Optional LLM review must be opt-in and should document what content is sent.
- Validate and normalize user-provided paths before reading files.
- Keep command execution local, explicit, and bounded by timeouts.

## Definition of Done

A change is done only when:

- The requested behavior is implemented.
- Relevant tests are added or updated, especially for bug fixes.
- `pytest` has been run successfully.
- `ruff check .` has been run successfully.
- Any known skipped checks or unavailable tools are reported clearly.
- Security-sensitive files such as `.env` were not read or printed.
- Review results never claim success when tests or required checks fail.
- Documentation or examples are updated when user-facing behavior changes.
