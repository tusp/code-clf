# AI Coding Repository Template

An intelligent GitHub repository template that uses AI agents to automate the entire software development lifecycle. From requirement analysis to code implementation, this template leverages Claude AI and OpenAI Codex, and accelerates your development flow through automated GitHub Actions.

> 查看中文版本: [README-CN.md](README-CN.md)

## Overview

This template converts a GitHub Issue containing requirements into a fully automated development pipeline. Once you create an Issue with the requirement, AI agents will automatically execute:

1. **Requirement Analysis** – Generate a structured requirement analysis document
2. **Architecture Design** – Produce an architecture design document
3. **Solution Design** – Produce a solution / preliminary design specification
4. **Task Breakdown** – Decompose work into atomic, executable tasks
5. **Code Implementation** – Generate production-oriented code changes
6. **Review & Iteration** – Automatically perform code (or doc) review and apply revisions

All phases are orchestrated through GitHub Actions, including automatic branch management, PR creation, and label-driven workflow progression.

## Key Features

- **AI-Driven Development Pipeline** – End-to-end automation from requirement to code
- **Multi-Stage Workflow** – Dedicated AI workflow for each phase
- **Automatic Branch Management** – Feature branches created and updated automatically
- **AI Code Review Integration** – Aggregated dual-engine reviews powered by OpenAI Codex + Google Gemini CLI
- **Revision Support** – Each phase supports automated revision flows
- **Customizable Templates** – Flexible Issue templates & workflow configuration

## Getting Started

### Prerequisites

Before using this template you need:

1. A GitHub account with permission to create repositories
2. API Keys for AI services:
   - **Anthropic API Key** – For Claude AI agents (internal users: contact AI gateway owner)
   - **OpenAI API Key** – For Codex code reviewer (internal users: contact AI gateway owner)
   - **Google Gemini API Key** – For Gemini CLI reviewer (internal users: contact AI gateway owner)
3. **AI Proxy Gateway URL** to route Anthropic, Codex, and Gemini traffic (internal users: use the shared AI gateway)

### Setup Steps

#### 1. Create a Repository from the Template

Click “Use this template” at the top of the repository, or run:

```bash
gh repo create my-ai-project --template AICT-PoC/ai-coding-repo-template --internal
cd my-ai-project
```

#### 2. Configure Secrets

Path: **Settings -> Secrets and variables -> Actions -> New repository secret**

Required:

- `ANTHROPIC_API_KEY` – Your Claude (Anthropic) key
- `OPENAI_API_KEY` – Your OpenAI Codex key
- `CODEX_MODEL` – OpenAI model used for generating review feedback (obtain internally if needed)
- `GEMINI_API_KEY` – API key for the Google Gemini CLI reviewer
- `AI_PROXY_GATEWAY_URL` – Base URL for the AI proxy gateway used by Claude Code, Codex, and Gemini CLI
- `PAT_TOKEN` – Personal Access Token with Issue & Pull Request read/write permissions ([Create](https://github.com/settings/personal-access-tokens/new))

#### 3. Configure Variables

Path: **Settings -> Secrets and variables -> Actions -> Variables**

- `BOT_NAME` – Name of the review and revision bot
- `GEMINI_MODEL` – Gemini reviewer model ID (e.g. `gemini-3-pro-preview`)

### Usage Flow

#### 1. Create Your First AI-Driven Issue

1. Open the repository **Issues** tab
2. Click **New Issue**
3. Choose the **“Requirement Submission”** template
4. Fill in:
   - **Requirement Description** – Background & problem statement
   - **Requirement Details** – User stories, features, flows
   - **Acceptance Criteria** – Conditions for success
   - **Additional Notes** – Prototypes, references, etc.
5. Create the issue

#### 2. Trigger Stage 1 (Requirement Analysis)

Add the `ai-analysis` label via the UI or CLI:

```bash
gh issue edit <issue-number> --add-label "ai-analysis"
```

#### 3. Automated Actions

Once the label is applied, AI agents will:

- Create a feature branch: `feature/issue-<number>`
- Generate the requirement analysis document
- Open a PR containing the document
- Perform AI review (as PR comments)
- Trigger automated revisions based on feedback

#### 4. Human Collaboration & Iteration

Each completed “generation” workflow produces a PR targeting `feature/issue-<number>` that includes the generated doc (e.g. `docs/architecture/issue-<number>.md`). You can:

- Trigger AI review by commenting with this format(Automatically triggers once on PR creation.):

```plaintext
@[BOT_NAME] /review
```

- Trigger AI revision by commenting with this format(Automatically triggers once on PR creation.):

```plaintext
@[BOT_NAME] Review Comments
```

#### 5. Phase Advancement via Labels

Subsequent phases (Architecture Design → High-Level Design → Task Breakdown → Coding Implementation) typically proceed automatically:

1. Previous phase PR merged
2. `script-auto-update-issue-label.yml` updates the Issue label (e.g. `ai-analysis` -> `ai-arch-design`)
3. The next phase "generation" workflow runs automatically

## Workflow Phases

The template includes 5 primary phases; each supports generation, review, and revision:

### Phase 1: Requirement Analysis (`ai-analysis`)

- **Generate**: Create structured requirement analysis document
- **Review**: AI validates completeness
- **Revise**: Update doc based on feedback
- **Output**: `docs/requirements/issue-<number>.md`

### Phase 2: Architecture Design (`ai-arch-design`)

- **Generate**: Produce architecture design document
- **Review**: Validate architectural decisions
- **Revise**: Optimize architecture plan
- **Output**: `docs/architecture/issue-<number>.md`

### Phase 3: Solution / High-Level Design (`ai-high-level-design`)

- **Generate**: Produce high-level / detailed solution specification
- **Review**: Check integrity & feasibility
- **Revise**: Improve design per feedback
- **Output**: `docs/high-level-design/issue-<number>.md`

### Phase 4: Task Breakdown (`ai-task-breakdown`)

- **Generate**: Decompose into atomic tasks
- **Review**: Validate granularity & dependencies
- **Revise**: Adjust task structure
- **Output**: `docs/task-breakdown/issue-<number>.md`

### Phase 5: Coding Implementation (`ai-coding`)

- **Generate**: Implement actual code changes
- **Review**: Perform AI code review
- **Revise**: Fix issues & enhance quality
- **Output**: Working code + `docs/coding/issue-<number>.md`

## Workflow Files

### Core Automation Scripts

- `script-issue-feature-branch.yml` – Automatically create feature branch when Issue opens
- `script-auto-update-issue-label.yml` – Advance Issue label after PR merge

### Generation Workflows

- `ai-generate-requirement-analysis.yml` – Phase 1: Requirement Analysis
- `ai-generate-arch-design.yml` – Phase 2: Architecture Design
- `ai-generate-high-level-design.yml` – Phase 3: Solution / High-Level Design
- `ai-generate-task-breakdown.yml` – Phase 4: Task Breakdown
- `ai-generate-coding.yml` – Phase 5: Coding Implementation

### Review Workflows

- `ai-review-requirement-analysis.yml` – Review requirement analysis
- `ai-review-arch-design.yml` – Review architecture design
- `ai-review-high-level-design.yml` – Review high-level design
- `ai-review-task-breakdown.yml` – Review task breakdown
- `ai-review-coding.yml` – Review code implementation

### Revision Workflows

- `ai-revise-requirement-analysis.yml` – Revise requirement analysis
- `ai-revise-arch-design.yml` – Revise architecture design
- `ai-revise-high-level-design.yml` – Revise high-level design
- `ai-revise-task-breakdown.yml` – Revise task breakdown
- `ai-revise-coding.yml` – Revise code implementation

## Branch Strategy

Structured branching pattern:

```plaintext
main (production)
  └─ feature/issue-<number> (Issue feature branch)
       ├─ auto/requirement-analysis-issue-<number>
       ├─ auto/arch-design-issue-<number>
       ├─ auto/high-level-design-issue-<number>
       ├─ auto/task-breakdown-issue-<number>
       └─ auto/coding-issue-<number>
```

- **main** – Production branch
- **feature/issue-N** – Issue-specific feature branch (auto-created)
- **auto/*-issue-N** – Per-phase working branches (auto-created)

All auto-generated PRs target `feature/issue-N`. Once all phases finish, merge into `main`.

## Documentation Structure

Documents are stored under `docs/`:

```plaintext
docs/
  requirements/       # Requirement analysis documents
  architecture/       # Architecture design documents
  high-level-design/  # High-level design specifications
  task-breakdown/     # Task breakdown documents
  coding/             # Implementation records
```

Naming convention: `issue-<number>.md`

## Support

If you need help:

- Open an issue in this repository
- Review existing workflow documents
- Inspect GitHub Actions logs for debugging

## Contributing

Contributions are welcome! Submit Issues or Pull Requests to improve this template.
