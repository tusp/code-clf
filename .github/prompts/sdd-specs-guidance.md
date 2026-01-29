# SDD Specs 使用指南

## 概述

SDD (Specification-Driven Development) Specs 是项目的规格文档，包含项目约定、架构设计和功能规格。在执行任何开发任务前，应先检查并参考这些规格文档。

## 目录结构

```
.sdd/specs/
├── constitution.yaml    # 项目宪法 - 开发约定、编码规范、架构原则
├── project.yaml         # 项目配置 - 项目元信息、技术栈、依赖关系
├── ai_config.yaml       # AI 配置 - AI 辅助开发的配置和约束
└── features/            # 功能规格目录
    └── <feature-name>/
        ├── biz.yaml     # 业务规格 - 功能需求、用户故事、业务规则
        └── tech.yaml    # 技术规格 - 技术实现方案、接口设计、数据模型
```

## 使用流程

### Phase 0: SDD Specs 检查

在开始任何设计或实现工作前，执行以下检查：

1. **检查 Specs 目录是否存在**
   ```bash
   test -d .sdd/specs && echo "SDD Specs 存在" || echo "SDD Specs 不存在"
   ```

2. **如果存在，读取核心规格文件**：
   - 使用 Read 工具读取 `.sdd/specs/constitution.yaml`
   - 使用 Read 工具读取 `.sdd/specs/project.yaml`
   - 使用 Read 工具读取 `.sdd/specs/ai_config.yaml`（如存在）

3. **列出并读取相关功能规格**：
   - 遍历 `.sdd/specs/features/` 目录
   - 识别与当前任务相关的功能模块
   - 读取相关的 `biz.yaml` 和 `tech.yaml`

### 生成类任务指南

在生成需求分析、技术设计、任务拆分或代码时：

1. **遵循项目宪法**
   - constitution.yaml 中定义的编码规范必须严格遵守
   - 架构原则和设计模式应保持一致
   - 命名约定和目录结构应符合规范

2. **参考现有功能规格**
   - 查看相似功能的技术实现方案
   - 保持接口设计风格一致
   - 复用已定义的数据模型和组件

3. **基于 Specs 制定方案**
   - 明确标注哪些决策基于已有 Specs
   - 如需新增或修改规格，在方案中说明
   - 如有冲突或疑问，记录在"待澄清问题"中

4. **方案确认输出**
   - 在 PR 描述或文档中输出方案概要
   - 列出参考的 Specs 文件
   - 标注新增设计与已有规格的关系

### 评审类任务指南

在评审需求分析、技术设计、任务拆分或代码时：

1. **一致性检查**
   - 检查是否符合 constitution.yaml 中的开发规范
   - 检查是否与现有功能规格保持架构一致
   - 检查命名、目录结构是否符合约定

2. **完整性检查**
   - 如涉及新功能，评估是否需要补充 biz.yaml/tech.yaml
   - 检查是否有遗漏的依赖关系或接口定义
   - 评估对现有功能的影响

3. **评审反馈格式**
   - 明确指出与 Specs 不一致的地方
   - 引用具体的规格文件和条目
   - 提供符合规格的修改建议

## 示例

### 读取 Specs 示例

```
# 1. 检查 specs 目录
test -d .sdd/specs

# 2. 读取项目宪法
Read .sdd/specs/constitution.yaml

# 3. 读取项目配置
Read .sdd/specs/project.yaml

# 4. 列出功能规格
ls .sdd/specs/features/

# 5. 读取相关功能规格
Read .sdd/specs/features/<feature-name>/biz.yaml
Read .sdd/specs/features/<feature-name>/tech.yaml
```

### 方案输出示例

```markdown
## 方案概要

### 参考的 SDD Specs
- `.sdd/specs/constitution.yaml` - 遵循 RESTful API 设计规范
- `.sdd/specs/features/user-auth/tech.yaml` - 复用认证模块接口

### 设计决策
1. **API 设计**：基于 constitution.yaml 第 3.2 节 RESTful 规范
2. **数据模型**：扩展 user-auth 功能的 User 模型
3. **新增设计**：新增 `permissions` 字段（需补充 tech.yaml）

### 待澄清问题
- [ ] constitution.yaml 未定义缓存策略，建议采用 Redis，待确认
```

## 注意事项

- 如果 `.sdd/specs/` 目录不存在，跳过 Specs 相关步骤，正常执行任务
- Specs 文件使用 YAML 格式，注意解析时保持格式正确
- 对 Specs 的修改建议应单独记录，不要直接修改规格文件
- 如发现 Specs 与实际代码不一致，应在评审意见中标注
