# AI 编码仓库模板

一个智能的 GitHub 仓库模板，使用 AI 代理自动化整个软件开发生命周期。从需求分析到代码实现，本模板利用 Claude AI 和 OpenAI Codex，通过自动化的 GitHub Actions 加速你的开发流程。

> 查看英文版本: [README.md](README.md)

## 概览

该模板将 GitHub Issue 转化为全自动开发流水线。当你创建一个带需求的 Issue 后，AI 代理会自动执行：

1. **需求分析** - 生成结构化的需求分析文档
2. **架构设计** - 创建架构设计文档
3. **方案设计** - 产出概要设计
4. **任务分解** - 将工作拆分为原子、可执行的任务
5. **代码实现** - 生成可用于生产的代码实现
6. **审查与迭代** - 自动执行代码审查与修订

所有阶段均通过 GitHub Actions 编排，包含自动分支管理、PR 创建、以及基于标签的工作流推进。

## 功能特性

- **AI 驱动开发流水线** - 从需求到代码的端到端自动化
- **多阶段工作流** - 每个阶段有专属 AI 代理
- **自动分支管理** - 自动创建与管理功能分支
- **代码审查集成** - 基于 OpenAI Codex + Google Gemini CLI 的双引擎聚合审查
- **修订支持** - 每个开发阶段均支持自动修订工作流
- **可定制模板** - 灵活的 Issue 模板与工作流配置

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

- `ANTHROPIC_API_KEY` - 你的 Anthropic Key（内部可联系 AI 网关负责人获取）
- `OPENAI_API_KEY` - 你的 OpenAI Key（内部可联系 AI 网关负责人获取）
- `GEMINI_API_KEY` - 你的 Gemini Key（内部可联系 AI 网关负责人获取）
- `CODEX_MODEL` - 用于产出评审的 OpenAI 模型（内部可联系 AI 网关负责人获取）
- `AI_PROXY_GATEWAY_URL` - 提供给 Claude Code、Codex 与 Gemini CLI 使用的代理网关地址
- `PAT_TOKEN` - 具有指定仓库 issue 和 pull request 读写权限的 Personal Access Token ([创建](https://github.com/settings/personal-access-tokens/new))

#### 3. 配置变量

路径：**Settings -> Secrets and variables -> Actions -> Variables**

- `BOT_NAME` - 用于评审及修订的机器人名称
- `GEMINI_MODEL` - Gemini 审查模型 ID（例如 `gemini-3-pro-preview`）

### 使用流程

#### 1. 创建你的第一个 AI 驱动 Issue

1. 打开仓库的 **Issues** 标签页
2. 点击 **New Issue**
3. 选择 **“需求提交”** 模板
4. 填写需求详情：
   - **需求描述** - 背景与问题说明
   - **需求详情** - 用户故事、功能、流程
   - **验收标准** - 成功判定条件
   - **补充说明** - 原型、参考资料等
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

当某阶段的“生成”工作流完成后，会产生一个指向 `feature/issue-<number>` 的自动生成 PR（包含对应文档路径，如 `docs/architecture/issue-<number>.md`）。你可以：

- 以下形式的 PR 评论可以触发 AI 评审（PR 创建时会自动触发一次）：

```plaintext
@[BOT_NAME] /review
```

- 以下形式的 PR 评论可以触发 AI 修订（PR 创建时会自动触发一次）：

```plaintext
@[BOT_NAME] 单元测试缺少失败场景，请补充并修复。
```

#### 5. 阶段推进与标签流转

后续阶段（架构设计 -> 概要设计 -> 任务分解 -> 代码实现）通常由标签自动流转触发：

1. 上一阶段 PR 合并
2. `script-auto-update-issue-label.yml` 更新 Issue 标签（如 `ai-analysis` -> `ai-arch-design`）
3. 新阶段对应 *生成工作流* 自动运行

## 工作流阶段

模板包含 5 个主要阶段，每个阶段支持生成、审查与修订功能：

### 阶段 1：需求分析 (`ai-analysis`)

- **生成**：创建结构化需求分析文档
- **审查**：AI 检查完整性
- **修订**：根据反馈更新文档
- **输出**：`docs/requirements/issue-<number>.md`

### 阶段 2：架构设计 (`ai-arch-design`)

- **生成**：生成架构设计文档
- **审查**：验证架构决策
- **修订**：优化架构方案
- **输出**：`docs/architecture/issue-<number>.md`

### 阶段 3：概要设计 (`ai-high-level-design`)

- **生成**：创建详细设计规范
- **审查**：检查完整性与可行性
- **修订**：根据反馈改进设计
- **输出**：`docs/high-level-design/issue-<number>.md`

### 阶段 4：任务分解 (`ai-task-breakdown`)

- **生成**：拆分为原子任务
- **审查**：验证粒度与依赖
- **修订**：调整任务结构
- **输出**：`docs/task-breakdown/issue-<number>.md`

### 阶段 5：代码实现 (`ai-coding`)

- **生成**：实现实际代码改动
- **审查**：执行代码审查
- **修订**：修复问题并提升质量
- **输出**：工作代码 + `docs/coding/issue-<number>.md`

## 工作流文件

### 核心自动化脚本

- `script-issue-feature-branch.yml` - Issue 打开时自动创建特性分支
- `script-auto-update-issue-label.yml` - PR 合并后自动推进 Issue 标签

### 生成工作流

- `ai-generate-requirement-analysis.yml` - 阶段 1：需求分析
- `ai-generate-arch-design.yml` - 阶段 2：架构设计
- `ai-generate-high-level-design.yml` - 阶段 3：概要设计
- `ai-generate-task-breakdown.yml` - 阶段 4：任务分解
- `ai-generate-coding.yml` - 阶段 5：代码实现

### 评审工作流

- `ai-review-requirement-analysis.yml` - 评审需求文档
- `ai-review-arch-design.yml` - 评审架构设计
- `ai-review-high-level-design.yml` - 评审概要设计
- `ai-review-task-breakdown.yml` - 评审任务分解
- `ai-review-coding.yml` - 评审代码实现

### 修订工作流

- `ai-revise-requirement-analysis.yml` - 修订需求分析
- `ai-revise-arch-design.yml` - 修订架构设计
- `ai-revise-high-level-design.yml` - 修订概要设计
- `ai-revise-task-breakdown.yml` - 修订任务分解
- `ai-revise-coding.yml` - 修订代码

## 分支策略

采用结构化分支模式：

```plaintext
main (生产)
  └─ feature/issue-<number> (Issue 功能分支)
       ├─ auto/requirement-analysis-issue-<number>
       ├─ auto/arch-design-issue-<number>
       ├─ auto/high-level-design-issue-<number>
       ├─ auto/task-breakdown-issue-<number>
       └─ auto/coding-issue-<number>
```

- **main** - 生产分支
- **feature/issue-N** - 每个 Issue 的功能分支（自动创建）
- **auto/*-issue-N** - 每个阶段的工作分支（自动创建）

所有自动生成的 PR 都以对应 `feature/issue-N` 分支为目标，待全部阶段完成后再合并到 `main`。

## 文档结构

生成的文档位于 `docs/` 目录：

```plaintext
docs/
  requirements/       # 需求分析文档
  architecture/       # 架构设计文档
  high-level-design/  # 概要设计规格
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
