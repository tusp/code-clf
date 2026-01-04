# AI 编码仓库模板

一个智能的 GitHub 仓库模板，使用 AI 代理自动化整个软件开发生命周期。从需求分析到代码实现，本模板利用 Claude AI、OpenAI Codex 以及 Gemini CLI，通过自动化的 GitHub Actions 加速你的开发流程。

> 查看英文版本: [README.md](README.md)

## 概览

该模板将 GitHub Issue 转化为全自动开发流水线。当你创建一个带需求的 Issue 后，AI 代理会自动执行：

1. **需求分析** - 生成结构化的需求分析文档
2. **技术设计** - 创建技术设计文档（涵盖架构决策与详细设计）
3. **任务分解** - 将工作拆分为原子、可执行的任务
4. **代码实现** - 生成可用于生产的代码实现
5. **审查与迭代** - 自动执行代码审查与修订

此外，还提供 **步骤 0：AI 初始化** 工作流，用于为已有项目初始化 AI 基础部分（如 `CLAUDE.md`）。

所有阶段均通过 GitHub Actions 编排，包含自动分支管理、PR 创建、以及基于标签的工作流推进。

## 功能特性

- **AI 驱动开发流水线** - 从需求到代码的端到端自动化
- **多阶段工作流** - 每个阶段有专属 AI 代理（4 个主要阶段 + 初始化）
- **自动分支管理** - 自动创建与管理功能分支
- **代码审查集成** - 基于 OpenAI Codex + Google Gemini CLI 的双引擎聚合审查
- **修订支持** - 每个开发阶段均支持自动修订工作流
- **可定制模板** - 灵活的 Issue 模板与工作流配置
- **AI 项目初始化** - 通过专属工作流为已有项目初始化 AI 基础部分

## 快速开始

### 先决条件

使用该模板前，你需要：

1. 具备可创建仓库的 Github 账号
2. AI 服务的 API Key：
   - **Anthropic API Key** - 用于 Claude Code 智能体 (内部可联系 AI 网关负责人获取)
   - **OpenAI API Key** - 用于 Codex 代码审查 (内部可联系 AI 网关负责人获取)
   - **Google Gemini API Key** - 用于 Gemini CLI 代码审查 (内部可联系 AI 网关负责人获取)
3. **AI Proxy Gateway URL** - 统一代理 Claude、Codex 与 Gemini 流量（内部可联系 AI 网关负责人获取）

### 安装步骤

#### 1. 基于模板创建仓库

点击仓库顶部的 “Use this template” 按钮，或使用命令：

```bash
gh repo create my-ai-project --template AICT-PoC/ai-coding-repo-template --internal
cd my-ai-project
```

#### 2. 配置 Secrets

进入仓库设置添加以下 Secrets：

路径：**Settings -> Secrets and variables -> Actions -> New repository secret**

必需：

- `ANTHROPIC_API_KEY` - 你的 Anthropic Key
- `OPENAI_API_KEY` - 你的 OpenAI Key
- `GEMINI_API_KEY` - 你的 Vertex AI Key
- `CODEX_MODEL` - 用于产出评审的 OpenAI 模型（内部可联系 AI 网关负责人获取）
- `AI_PROXY_GATEWAY_URL` - 提供给 Claude Code、Codex 与 Gemini CLI 使用的代理网关地址
- `PAT_TOKEN` - 具有指定仓库 issue 和 pull request 读写权限的 Personal Access Token
  - `Resource owner` 需要选择对应组织
  - `Repository access` 尽量仅选择需要的仓库（出于安全考量）
  - [点击前往创建](https://github.com/settings/personal-access-tokens/new)

#### 3. 配置变量

路径：**Settings -> Secrets and variables -> Actions -> Variables**

- `BOT_NAME` - 用于评审及修订的机器人名称
- `GEMINI_MODEL` - Gemini 审查模型 ID（例如 `gemini-3-pro-preview`）

#### 4. 添加 Runner 可访问权限

需要找组织管理员添加指定 Runner 访问仓库的权限（因 Runner 资源需付费，故此处不放开全部访问权限）

#### 5. 安装 Claude Github APP

安装 Claude Github App 以便 Claude Code 有权限进行提交

- `Repository access` 尽量仅选择需要的仓库（出于安全考量）
- [点击前往安装](https://github.com/apps/claude/installations/new)

### 使用流程

#### 1. 创建你的第一个 AI 驱动 Issue

1. 打开仓库的 **Issues** 标签页
2. 点击 **New Issue**
3. 选择 **“需求提交”** 模板
4. 填写需求详情：
   - **需求描述** - 背景与问题说明
   - 需求详情（选填） - 用户故事、功能、流程
   - 验收标准（选填） - 成功判定条件
   - 补充说明（选填） - 原型、参考资料等
5. 创建 Issue

#### 2. 触发 AI 工作流（进入阶段 1：需求分析）

通过 GitHub UI 给 Issue 添加 `ai-analysis` 标签，或使用命令：

```bash
gh issue edit <issue-number> --add-label "ai-analysis"
```

#### 3. 自动化过程

添加标签后，AI 代理将自动：

- 创建特性分支：`feature/issue-<number>`
- 生成需求分析文档
- 创建包含需求分析文档的 PR
- 执行 AI 评审（以评论形式输出）
- 根据评审意见触发修订

#### 4. 迭代与人工协作

当某阶段的“生成”工作流完成后，会产生一个指向 `feature/issue-<number>` 的自动生成 PR（包含对应文档路径，如 `docs/tech-design/issue-<number>.md`）。你可以：

- 以下形式的 PR 评论可以触发 AI 评审（PR 创建时会自动触发一次）：

```plaintext
@[BOT_NAME] /review
```

- 以下形式的 PR 评论可以触发 AI 修订（PR 创建时会自动触发一次）：

```plaintext
@[BOT_NAME] 单元测试缺少失败场景，请补充并修复。
```

#### 5. 阶段推进与标签流转

后续阶段（技术设计 -> 任务分解 -> 代码实现）通常由标签自动流转触发：

1. 上一阶段 PR 合并
2. `script-auto-update-issue-label.yml` 更新 Issue 标签（如 `ai-analysis` -> `ai-tech-design`）
3. 新阶段对应 *生成工作流* 自动运行

## 工作流阶段

模板包含 4 个主要阶段和一个可选的初始化步骤，每个阶段支持生成、审查与修订功能：

### 阶段 0：AI 初始化 (`ai-init`) – 可选

- **目的**：为已有项目初始化 AI 基础部分（如 `CLAUDE.md`）
- **触发**：使用 "AI 初始化" 模板创建 Issue（自动添加 `ai-init` 标签）
- **输出**：`CLAUDE.md` 及其他必要的 AI 配置文件
- **说明**：这是针对已有代码库的一次性设置步骤

### 阶段 1：需求分析 (`ai-analysis`)

- **生成**：创建结构化需求分析文档
- **审查**：AI 检查完整性
- **修订**：根据反馈更新文档
- **输出**：`docs/requirements/issue-<number>.md`

### 阶段 2：技术设计 (`ai-tech-design`)

- **生成**：生成技术设计文档（涵盖架构决策、数据模型、API 设计与实现细节）
- **审查**：验证技术决策与可行性
- **修订**：根据反馈优化设计
- **输出**：`docs/tech-design/issue-<number>.md`

### 阶段 3：任务分解 (`ai-task-breakdown`)

- **生成**：拆分为原子任务
- **审查**：验证粒度与依赖
- **修订**：调整任务结构
- **输出**：`docs/task-breakdown/issue-<number>.md`

### 阶段 4：代码实现 (`ai-coding`)

- **生成**：实现实际代码改动
- **审查**：执行代码审查
- **修订**：修复问题并提升质量
- **输出**：工作代码 + `docs/coding/issue-<number>.md`

## 工作流文件

### 核心自动化脚本

- `script-issue-feature-branch.yml` - Issue 打开时自动创建特性分支
- `script-auto-update-issue-label.yml` - PR 合并后自动推进 Issue 标签

### 初始化工作流

- `ai-initialize.yml` - 阶段 0：AI 项目初始化

### 生成工作流

- `ai-generate-requirement-analysis.yml` - 阶段 1：需求分析
- `ai-generate-tech-design.yml` - 阶段 2：技术设计
- `ai-generate-task-breakdown.yml` - 阶段 3：任务分解
- `ai-generate-coding.yml` - 阶段 4：代码实现

### 评审工作流

- `ai-review-requirement-analysis.yml` - 评审需求文档
- `ai-review-tech-design.yml` - 评审技术设计
- `ai-review-task-breakdown.yml` - 评审任务分解
- `ai-review-coding.yml` - 评审代码实现

### 修订工作流

- `ai-revise-requirement-analysis.yml` - 修订需求分析
- `ai-revise-tech-design.yml` - 修订技术设计
- `ai-revise-task-breakdown.yml` - 修订任务分解
- `ai-revise-coding.yml` - 修订代码

## 分支策略

采用结构化分支模式：

```plaintext
main (生产)
  ├─ feature/ai-init-<number> (AI 初始化分支，可选)
  └─ feature/issue-<number> (Issue 功能分支)
       ├─ auto/requirement-analysis-issue-<number>
       ├─ auto/tech-design-issue-<number>
       ├─ auto/task-breakdown-issue-<number>
       └─ auto/coding-issue-<number>
```

- **main** - 生产分支
- **feature/ai-init-N** - AI 初始化分支（初始化工作流自动创建）
- **feature/issue-N** - 每个 Issue 的功能分支（自动创建）
- **auto/*-issue-N** - 每个阶段的工作分支（自动创建）

所有自动生成的 PR 都以对应 `feature/issue-N` 分支为目标，待全部阶段完成后再合并到 `main`。

## 文档结构

生成的文档位于 `docs/` 目录：

```plaintext
docs/
  requirements/       # 需求分析文档
  tech-design/        # 技术设计文档
  task-breakdown/     # 任务分解文档
  coding/             # 实现记录
```

命名格式统一为：`issue-<number>.md`

## 支持

如需帮助：

- 在本仓库中创建 Issue
- 查看现有工作流文档
- 查阅 GitHub Actions 日志以调试

## 贡献

欢迎贡献！可通过提交 Issue 或 Pull Request 改进本模板。
