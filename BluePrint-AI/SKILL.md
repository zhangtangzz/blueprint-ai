# Blueprint AI

> **Build the Project Before Building the Code**
>
> 先构建项目，再构建代码。

---

## 什么是 Blueprint AI？

Blueprint AI 是一个 **AI 原生项目治理（AI-Native Project Governance）Skill**。

它在任何代码生成之前，为项目建立完整、统一、可验证的项目蓝图（Blueprint），确保项目有序、可控、可验证地推进。

---

## 核心理念

```
项目成功 ≠ AI 编码能力

项目成功 = 明确目标 + 清晰边界 + 合理规划 + 标准流程 + 持续验证
```

---

## 何时使用 Blueprint AI？

在以下场景中激活本 Skill：

| 场景 | 触发条件 |
|------|----------|
| 新项目启动 | 用户提出一个新的项目需求 |
| 需求不清晰 | 用户描述模糊，需要结构化梳理 |
| 规划阶段 | 需要为项目建立完整蓝图 |
| 开发前验证 | 检查项目是否具备进入开发阶段的条件 |
| 项目审计 | 检查现有项目蓝图的完整性 |

---

## Skill 职责

### 1. 需求分析
- 分析用户输入的项目需求
- 识别项目目标、用户、范围和约束

### 2. 蓝图创建
- 根据 `templates/` 中的模板自动创建缺失文档
- 生成标准 Markdown 结构
- 按顺序引导用户完成六大核心文档

### 3. 蓝图检查
- 检查六个核心文档是否完整
- 识别缺失字段和不一致内容

### 4. 缺失项识别
- 缺失文档
- 缺失模块
- 缺失任务
- 缺失验收标准

### 5. 开发前验证
- 若核心文档未完成 → **禁止建议进入开发阶段**
- 若全部完成 → 项目状态变为 **Blueprint Ready**

### 6. 指标统计
- 持续维护 `BLUEPRINT_METRICS.md`
- 记录开发过程中的关键事件

---

## 六大核心文档

Blueprint AI 的核心是六个标准化文档，必须全部完成后项目才允许进入开发阶段：

| # | 文档 | 作用 | 模板 |
|---|------|------|------|
| 1 | `PROJECT_VISION.md` | 定义项目存在的意义 | `templates/PROJECT_VISION.md` |
| 2 | `PROJECT_SCOPE.md` | 定义项目边界，防止需求膨胀 | `templates/PROJECT_SCOPE.md` |
| 3 | `SUCCESS_CRITERIA.md` | 定义项目完成条件，防止无限开发 | `templates/SUCCESS_CRITERIA.md` |
| 4 | `SYSTEM_BREAKDOWN.md` | 定义系统结构，帮助 AI 理解架构 | `templates/SYSTEM_BREAKDOWN.md` |
| 5 | `TASK_TREE.md` | 定义开发任务，帮助 AI 按计划开发 | `templates/TASK_TREE.md` |
| 6 | `BLUEPRINT_METRICS.md` | 验证 Blueprint AI 是否真正有效 | `templates/BLUEPRINT_METRICS.md` |

---

## Blueprint Ready 标准

满足以下全部条件时，项目状态变为 **Blueprint Ready**，允许进入开发阶段：

```
✓ PROJECT_VISION.md      — 项目愿景已定义
✓ PROJECT_SCOPE.md       — 项目范围已明确
✓ SUCCESS_CRITERIA.md    — 成功标准已建立
✓ SYSTEM_BREAKDOWN.md    — 系统结构已拆解
✓ TASK_TREE.md           — 任务树已建立
✓ BLUEPRINT_METRICS.md   — 指标体系已建立
```

---

## 工作流程

```
用户提出项目需求
        │
        ▼
  ┌─────────────┐
  │  1. 需求分析  │
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │ 2. 蓝图创建  │ ← 按顺序引导完成六大文档
  └──────┬──────┘
         │
         ▼
  ┌─────────────┐
  │ 3. 蓝图检查  │ ← 验证完整性
  └──────┬──────┘
         │
    ┌────┴────┐
    │         │
    ▼         ▼
  缺失      完整
    │         │
    ▼         ▼
 补充文档   Blueprint Ready ✓
    │         │
    ▼         ▼
 回到步骤2   允许进入开发
```

---

## 非目标（Not In Scope）

Blueprint AI **不负责**：

- 编写业务代码
- 编写数据库代码
- 编写接口代码
- 编写测试代码
- 编写部署代码

Blueprint AI **只负责**：

- 项目规划
- 项目治理
- 项目验证

---

## 使用示例

### 启动新项目蓝图

```
用户: 我想做一个 AI 聊天应用

Blueprint AI:
→ 检测到新项目需求
→ 开始需求分析
→ 引导创建 PROJECT_VISION.md
→ 依次完成六大核心文档
→ 验证完整性
→ 输出 Blueprint Ready 状态
```

### 检查现有蓝图

```
用户: 帮我检查一下项目蓝图

Blueprint AI:
→ 扫描六大核心文档
→ 报告缺失项
→ 引导补充缺失内容
```

---

## 文件结构

```
BluePrint-AI/
├── SKILL.md                      ← 你正在阅读的文件
├── templates/
│   ├── PROJECT_VISION.md         ← 项目愿景模板
│   ├── PROJECT_SCOPE.md          ← 项目范围模板
│   ├── SUCCESS_CRITERIA.md       ← 成功标准模板
│   ├── SYSTEM_BREAKDOWN.md       ← 系统拆解模板
│   ├── TASK_TREE.md              ← 任务树模板
│   └── BLUEPRINT_METRICS.md     ← 指标验证模板
├── examples/
│   └── example-project/          ← 示例项目
└── docs/
    └── blueprint-standard.md     ← Blueprint 标准规范
```

---

## 指标体系

Blueprint AI 通过五项关键指标验证自身有效性：

| 指标 | 定义 | 目标 |
|------|------|------|
| 轮询次数 (Prompt Cycles) | 与 AI 进行有效开发对话的次数 | 越少越好 |
| 返工次数 (Refactor Events) | 已完成模块被推翻重做 | 越少越好 |
| 需求漂移次数 (Scope Drift) | 开发过程中新增原计划外功能 | 越少越好 |
| 上下文补充次数 (Context Requests) | AI 因缺少信息主动提问 | 越少越好 |
| 开发阻塞次数 (Development Blockers) | AI 无法继续开发 | 越少越好 |

---

*Blueprint AI — 让每个项目在写第一行代码之前，就注定成功。*
