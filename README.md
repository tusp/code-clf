# AI Coding Repository Template

An intelligent GitHub repository template that uses AI agents to automate the entire software development lifecycle. From requirement analysis to code implementation, this template leverages Claude AI, OpenAI Codex, and Gemini CLI, and accelerates your development flow through automated GitHub Actions.

> 查看中文版本: [README-CN.md](README-CN.md)

## Overview

This template converts a GitHub Issue containing requirements into a fully automated development pipeline. Once you create an Issue with the requirement, AI agents will automatically execute:

1. **Requirement Analysis** – Generate a structured requirement analysis document
2. **Technical Design** – Produce a technical design document covering architecture and detailed design
3. **Task Breakdown** – Decompose work into atomic, executable tasks
4. **Code Implementation** – Generate production-oriented code changes
5. **Review & Iteration** – Automatically perform code (or doc) review and apply revisions

Additionally, a **Step 0: AI Initialization** workflow is available for initializing AI foundations (e.g., `CLAUDE.md`) in existing projects.

All phases are orchestrated through GitHub Actions, including automatic branch management, PR creation, and label-driven workflow progression.

## Key Features

- **AI-Driven Development Pipeline** – End-to-end automation from requirement to code
- **Multi-Stage Workflow** – Dedicated AI workflow for each phase (4 main phases + initialization)
- **Automatic Branch Management** – Feature branches created and updated automatically
- **AI Code Review Integration** – Aggregated dual-engine reviews powered by OpenAI Codex + Google Gemini CLI
- **Revision Support** – Each phase supports automated revision flows
- **Customizable Templates** – Flexible Issue templates & workflow configuration
- **AI Project Initialization** – Initialize AI foundations for existing projects via dedicated workflow

## Getting Started

### 1. Create Your First AI-Driven Issue

1. Open the repository **Issues** tab
2. Click **New Issue**
3. Choose the **"需求提交"** (Requirement Submission) template
4. Fill in:
   - **需求描述** (Requirement Description) – Background & problem statement
   - 需求详情 (Requirement Details, optional) – User stories, features, flows
   - 验收标准 (Acceptance Criteria, optional) – Conditions for success
   - 补充说明 (Additional Notes, optional) – Prototypes, references, etc.
5. Create the issue

### 2. Trigger Stage 1 (Requirement Analysis)

Add the `ai-analysis` label via the UI or CLI:

```bash
gh issue edit <issue-number> --add-label "ai-analysis"
```

### 3. Automated Actions

Once the label is applied, AI agents will:

- Create a feature branch: `feature/issue-<number>`
- Generate the requirement analysis document
- Open a PR containing the document
- Perform AI review (as PR comments)
- Trigger automated revisions based on feedback

### 4. Human Collaboration & Iteration

Each completed "generation" workflow produces a PR targeting `feature/issue-<number>` that includes the generated doc (e.g. `docs/tech-design/issue-<number>.md`). You can:

- Trigger AI review by commenting with this format(Automatically triggers once on PR creation.):

```plaintext
@[BOT_NAME] /review
```

- Trigger AI revision by commenting with this format(Automatically triggers once on PR creation.):

```plaintext
@[BOT_NAME] Review Comments
```

### 5. Phase Advancement via Labels

Subsequent phases (Technical Design → Task Breakdown → Coding Implementation) typically proceed automatically:

1. Previous phase PR merged
2. `script-auto-update-issue-label.yml` updates the Issue label (e.g. `ai-analysis` -> `ai-tech-design`)
3. The next phase "generation" workflow runs automatically

## Workflow Phases

The template includes 4 primary phases plus an optional initialization step; each supports generation, review, and revision:

### Phase 0: AI Initialization (`ai-init`) – Optional

- **Purpose**: Initialize AI foundations (e.g., `CLAUDE.md`) for existing projects
- **Trigger**: Create an Issue using the "AI 初始化" template (automatically labeled `ai-init`)
- **Output**: `CLAUDE.md` and any necessary AI configuration files
- **Note**: This is a one-time setup step for existing codebases

### Phase 1: Requirement Analysis (`ai-analysis`)

- **Generate**: Create structured requirement analysis document
- **Review**: AI validates completeness
- **Revise**: Update doc based on feedback
- **Output**: `docs/requirements/issue-<number>.md`

### Phase 2: Technical Design (`ai-tech-design`)

- **Generate**: Produce technical design document (covering architecture decisions, data models, API design, and implementation details)
- **Review**: Validate technical decisions and feasibility
- **Revise**: Optimize design based on feedback
- **Output**: `docs/tech-design/issue-<number>.md`

### Phase 3: Task Breakdown (`ai-task-breakdown`)

- **Generate**: Decompose into atomic tasks
- **Review**: Validate granularity & dependencies
- **Revise**: Adjust task structure
- **Output**: `docs/task-breakdown/issue-<number>.md`

### Phase 4: Coding Implementation (`ai-coding`)

- **Generate**: Implement actual code changes
- **Review**: Perform AI code review
- **Revise**: Fix issues & enhance quality
- **Output**: Working code + `docs/coding/issue-<number>.md`

## Workflow Files

### Core Automation Scripts

- `script-issue-feature-branch.yml` – Automatically create feature branch when Issue opens
- `script-auto-update-issue-label.yml` – Advance Issue label after PR merge

### Initialization Workflow

- `ai-initialize.yml` – Phase 0: AI Project Initialization

### Generation Workflows

- `ai-generate-requirement-analysis.yml` – Phase 1: Requirement Analysis
- `ai-generate-tech-design.yml` – Phase 2: Technical Design
- `ai-generate-task-breakdown.yml` – Phase 3: Task Breakdown
- `ai-generate-coding.yml` – Phase 4: Coding Implementation

### Review Workflows

- `ai-review-requirement-analysis.yml` – Review requirement analysis
- `ai-review-tech-design.yml` – Review technical design
- `ai-review-task-breakdown.yml` – Review task breakdown
- `ai-review-coding.yml` – Review code implementation

### Revision Workflows

- `ai-revise-requirement-analysis.yml` – Revise requirement analysis
- `ai-revise-tech-design.yml` – Revise technical design
- `ai-revise-task-breakdown.yml` – Revise task breakdown
- `ai-revise-coding.yml` – Revise code implementation

## Branch Strategy

Structured branching pattern:

```plaintext
master (production)
  ├─ feature/ai-init-<number> (AI initialization branch, optional)
  └─ feature/issue-<number> (Issue feature branch)
       ├─ auto/requirement-analysis-issue-<number>
       ├─ auto/tech-design-issue-<number>
       ├─ auto/task-breakdown-issue-<number>
       └─ auto/coding-issue-<number>
```

- **master** – Production branch
- **feature/ai-init-N** – AI initialization branch (auto-created for init workflow)
- **feature/issue-N** – Issue-specific feature branch (auto-created)
- **auto/*-issue-N** – Per-phase working branches (auto-created)

All auto-generated PRs target `feature/issue-N`. Once all phases finish, merge into `master`.

## Documentation Structure

Documents are stored under `docs/`:

```plaintext
docs/
  requirements/       # Requirement analysis documents
  tech-design/        # Technical design documents
  task-breakdown/     # Task breakdown documents
  coding/             # Implementation records
```

Naming convention: `issue-<number>.md`

## Setup Guide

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

- `ANTHROPIC_API_KEY` – Your Anthropic Key
- `OPENAI_API_KEY` – Your OpenAI Key
- `GEMINI_API_KEY` – Your Vertex AI Key
- `CODEX_MODEL` – OpenAI model used for generating review feedback (obtain internally if needed)
- `AI_PROXY_GATEWAY_URL` – Base URL for the AI proxy gateway used by Claude Code, Codex, and Gemini CLI
- `PAT_TOKEN` – Personal Access Token with Issue & Pull Request read/write permissions
  - `Resource owner` should be set to the corresponding organization
  - `Repository access` should be limited to the required repositories (for security reasons)
  - [Create one here](https://github.com/settings/personal-access-tokens/new)

#### 3. Configure Variables

Path: **Settings -> Secrets and variables -> Actions -> Variables**

- `BOT_NAME` – Name of the review and revision bot
- `GEMINI_MODEL` – Gemini reviewer model ID (e.g. `gemini-3-pro-preview`)

#### 4. Add Runner Access Permissions

Contact the organization administrator to grant the designated Runner access to your repository (Runner resources require payment, so access is not open to all by default).

#### 5. Install Claude GitHub App

Install the Claude GitHub App so that Claude Code has permissions to make commits.

- `Repository access` should be limited to the required repositories (for security reasons)
- [Install here](https://github.com/apps/claude/installations/new)

## Support

If you need help:

- Open an issue in this repository
- Review existing workflow documents
- Inspect GitHub Actions logs for debugging

## Contributing

Contributions are welcome! Submit Issues or Pull Requests to improve this template.
