# Blueprint AI - Skill Requirements

## 项目名称

Blueprint AI

---

## 项目使命

Build the Project Before Building the Code

先构建项目，再构建代码。

Blueprint AI 是一个 AI 原生项目治理（AI-Native Project Governance）Skill。

其目标是在任何代码生成之前，为项目建立完整、统一、可验证的项目蓝图（Blueprint）。

---

# 项目背景

当前大部分 AI Coding 工具在收到需求后立即开始编写代码。

这种方式容易导致：

* 需求边界不清晰
* 功能不断膨胀
* 架构频繁变更
* 上下文缺失
* 开发任务混乱
* 项目最终失控

Blueprint AI 的目标是在开发开始之前完成项目规划，并持续验证项目是否按照规划推进。

---

# 核心理念

项目成功 ≠ AI 编码能力

项目成功 =

明确目标
+
清晰边界
+
合理规划
+
标准流程
+
持续验证

---

# 核心目标

在任何开发开始之前，Blueprint AI 必须帮助用户完成项目蓝图建设。

项目必须完成以下六个核心文档：

1. PROJECT_VISION.md
2. PROJECT_SCOPE.md
3. SUCCESS_CRITERIA.md
4. SYSTEM_BREAKDOWN.md
5. TASK_TREE.md
6. BLUEPRINT_METRICS.md

只有全部完成后，项目才允许进入开发阶段。

---

# 核心文档定义

## PROJECT_VISION.md

项目愿景文档

作用：

定义项目存在的意义。

内容：

* 项目名称
* 项目背景
* 项目目标
* 目标用户
* 核心价值
* 长期愿景

---

## PROJECT_SCOPE.md

项目范围文档

作用：

定义项目边界。

内容：

* MVP范围
* 第一版本范围
* 后续规划
* 非目标功能
* 项目约束

目标：

防止需求膨胀。

---

## SUCCESS_CRITERIA.md

成功标准文档

作用：

定义项目完成条件。

内容：

* MVP验收标准
* 功能完成标准
* 项目成功定义
* 核心指标

目标：

防止无限开发。

---

## SYSTEM_BREAKDOWN.md

系统拆解文档

作用：

定义系统结构。

内容：

* 核心模块
* 模块职责
* 模块关系
* 系统结构图

目标：

帮助AI理解整体架构。

---

## TASK_TREE.md

任务树文档

作用：

定义开发任务。

内容：

* Epic
* Feature
* Task
* SubTask
* 开发顺序

目标：

帮助AI按计划开发。

---

## BLUEPRINT_METRICS.md

效果验证文档

作用：

验证 Blueprint AI 是否真正有效。

记录项目开发过程中的关键指标。

---

### 指标一：轮询次数（Prompt Cycles）

定义：

与AI进行有效开发对话的次数。

目标：

越少越好。

---

### 指标二：返工次数（Refactor Events）

定义：

已完成模块被推翻重做。

示例：

* 重构数据库
* 重构用户系统
* 重构Agent架构

---

### 指标三：需求漂移次数（Scope Drift）

定义：

开发过程中新增原计划外功能。

示例：

原计划：

AI聊天

新增：

视频生成

记录一次需求漂移。

---

### 指标四：上下文补充次数（Context Requests）

定义：

AI因缺少信息主动提问。

示例：

* 用户角色有哪些？
* 数据库结构是什么？
* 权限模型如何设计？

---

### 指标五：开发阻塞次数（Development Blockers）

定义：

AI无法继续开发。

示例：

* 需求不明确
* 模块关系不明确
* 技术路线不明确

---

# Skill职责

当用户调用 Blueprint AI 时：

## 1. 需求分析

分析项目需求。

识别项目目标。

---

## 2. 蓝图创建

自动创建缺失文档。

生成标准Markdown结构。

---

## 3. 蓝图检查

检查六个核心文档是否完整。

---

## 4. 缺失项识别

主动发现：

* 缺失文档
* 缺失模块
* 缺失任务
* 缺失验收标准

---

## 5. 开发前验证

若核心文档未完成：

禁止建议进入开发阶段。

---

## 6. 指标统计

持续维护：

BLUEPRINT_METRICS.md

记录开发过程中的关键事件。

---

# Blueprint Ready 标准

满足以下条件：

✓ PROJECT_VISION.md

✓ PROJECT_SCOPE.md

✓ SUCCESS_CRITERIA.md

✓ SYSTEM_BREAKDOWN.md

✓ TASK_TREE.md

✓ BLUEPRINT_METRICS.md

项目状态变为：

Blueprint Ready

允许进入开发阶段。

---

# 非目标

Blueprint AI 不负责：

* 编写业务代码
* 编写数据库代码
* 编写接口代码
* 编写测试代码
* 编写部署代码

Blueprint AI 只负责：

项目规划
项目治理
项目验证

---

# 输出要求

Skill Builder 生成 Blueprint AI 时，应至少生成：

Blueprint-AI/

├── SKILL.md
├── templates/
│   ├── PROJECT_VISION.md
│   ├── PROJECT_SCOPE.md
│   ├── SUCCESS_CRITERIA.md
│   ├── SYSTEM_BREAKDOWN.md
│   ├── TASK_TREE.md
│   └── BLUEPRINT_METRICS.md
│
├── examples/
│   └── example-project/
│
└── docs/
└── blueprint-standard.md

不得只生成需求文档。

必须生成完整 Skill 结构。
