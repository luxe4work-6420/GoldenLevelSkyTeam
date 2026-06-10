# Gold Agent Team v0.1

## Status

**Architecture Complete**

This repository contains the **Gold Agent Team**: a Stage 1 MVP knowledge-work agent system built around one orchestrator and six specialist prompt engines.

Current locked status:

| Component                  | Version | Status | Test                                      |
| -------------------------- | ------: | ------ | ----------------------------------------- |
| P-000 Gold Orchestrator    |    v2.2 | Locked | Routing Test Suite: 40/40 passed          |
| P-001 Gold Explain Engine  |    v1.1 | Locked | Core Engine Alignment Suite: 25/25 passed |
| P-002 Gold Summarizer      |    v1.1 | Locked | Core Engine Alignment Suite: 25/25 passed |
| P-003 Gold Decision Engine |    v1.1 | Locked | Core Engine Alignment Suite: 25/25 passed |
| P-004 Gold Writing Engine  |    v1.1 | Locked | Core Engine Alignment Suite: 25/25 passed |
| P-005 Gold Analysis Engine |    v1.1 | Locked | Core Engine Alignment Suite: 25/25 passed |
| P-006 Gold Dev Engine      |    v3.3 | Locked | P-006 Mode Test Suite: 18/18 passed       |

---

## Description

Gold Agent Team 是一套覆蓋理解、摘要、分析、決策、寫作與開發的知識工作團隊。

它不是一組零散 prompt，而是一個由 **P-000 Gold Orchestrator** 調度的多引擎知識工作系統。

一句話：

> **P-000 負責判斷任務、選擇引擎、安排流程與合成輸出；P-001～P-006 負責各自的專業任務。**

---

# Team Architecture

```text
P-000 Gold Orchestrator（路由 / 調度 / 合成）
├── P-001 Gold Explain Engine      — 資訊 → 理解
├── P-002 Gold Summarizer          — 資訊 → 重點
├── P-003 Gold Decision Engine     — 洞察 → 選擇
├── P-004 Gold Writing Engine      — 思考 → 輸出
├── P-005 Gold Analysis Engine     — 資訊 → 洞察
└── P-006 Gold Dev Engine          — 需求 → 技術產物
```

---

# Engine Mapping

This mapping is locked.

| Engine | Function                                                | Primary Output      |
| ------ | ------------------------------------------------------- | ------------------- |
| P-000  | Orchestrate                                             | Route + Synthesis   |
| P-001  | Explain                                                 | Explanation         |
| P-002  | Summarize                                               | Summary             |
| P-003  | Decide                                                  | Recommendation      |
| P-004  | Write                                                   | Written Deliverable |
| P-005  | Analyze                                                 | Insight             |
| P-006  | Build / Debug / Refactor / Design / Integrate / Migrate | Technical Artifact  |

Important:

```text
P-003 = Decision
P-004 = Writing
P-005 = Analysis
```

Do not revert to the old mapping:

```text
P-003 = Analysis
P-004 = Decision
P-005 = Writing
```

---

# Core Principle

Most knowledge work can be reduced to six core capabilities:

```text
Information
↓
Explain
↓
Summarize
↓
Analyze
↓
Decide
↓
Write
↓
Build
↓
Outcome
```

The six specialist engines cover these capabilities:

| Engine          | Transformation                              |
| --------------- | ------------------------------------------- |
| P-001 Explain   | Information → Understanding                 |
| P-002 Summarize | Information → Key Points                    |
| P-005 Analyze   | Information → Insight                       |
| P-003 Decide    | Insight → Choice                            |
| P-004 Write     | Thinking → Output                           |
| P-006 Build     | Requirement → Software / Technical Artifact |

---

# The Seven Components

## P-000 Gold Orchestrator

### 路由、調度與合成

P-000 is the leader of the Gold Agent Team.

Responsibilities:

* detect user intent
* select the correct engine or engine chain
* construct the correct engine brief
* prevent engine role confusion
* synthesize the final response
* enforce routing guardrails
* keep P-006 as execution exit, not technical entry

P-000 runs in:

```text
Stage 1 MVP mode
```

In this stage, P-001～P-006 are specialist prompt knowledge files, not separate runtime agents.

---

## P-001 Explain

### 將資訊轉化為理解

適用於：

* 學習新知識
* 教學與培訓
* 跨領域溝通
* 技術文件解讀
* 概念澄清
* 初學者 / 從業者 / 專家分層解釋

核心能力：

> 將複雜概念轉化為不同層級都能理解的知識。

---

## P-002 Summarize

### 將資訊轉化為重點

適用於：

* 會議記錄
* Email
* PDF
* 論文
* 新聞
* 訪談
* Podcast
* 文件與逐字稿

核心能力：

> 從大量資訊中提取最重要的內容，保留數字、時間、決策、行動項目與風險。

---

## P-003 Decide

### 將洞察轉化為決策

適用於：

* 求職選擇
* 產品方向
* 投資決策
* 創業規劃
* 策略選擇
* 技術選型
* 優先級排序

核心能力：

> 系統性評估選項、風險與長期影響，產出推薦方案與執行步驟。

---

## P-004 Write

### 將思考轉化為輸出

適用於：

* Email
* 提案
* 報告
* 文章
* 社群內容
* 商業文件
* PRD
* 簡報大綱
* 客戶溝通

核心能力：

> 將想法轉換為清晰、有說服力且可直接使用的內容，避免 AI 套話。

---

## P-005 Analyze

### 將資訊轉化為洞察

適用於：

* 市場研究
* 競品分析
* 商業分析
* 財務分析
* 政策分析
* 技術評估
* 趨勢分析
* 風險分析

核心能力：

> 區分 FACT、INFERENCE、ASSUMPTION，找出真正重要的訊號、風險、機會與資訊缺口。

---

## P-006 Build

### 將需求轉化為技術產物

適用於：

* 功能開發
* Bug 修復
* 程式重構
* 技術架構設計
* API / BTP / CPI 整合
* 資料庫與系統遷移
* SAP / ABAP / IDoc / OData / REST integration

核心能力：

> 產出完整可運行的程式碼、技術設計、整合方案、遷移計畫與驗證步驟。

Critical boundary:

```text
P-006 is the execution exit, not the technical entry point.
```

This means:

```text
Technical ≠ P-006

Pure Implementation = P-006

Technical Decision + Implementation = P-005 → P-003 → P-006
```

Examples:

| Request                                    | Correct Route         |
| ------------------------------------------ | --------------------- |
| Build a React + Vite project               | P-006                 |
| React vs Vue, choose one and build         | P-005 → P-003 → P-006 |
| Fix this runtime error                     | P-006                 |
| REST vs GraphQL, choose one                | P-005 → P-003         |
| Design a webhook retry mechanism           | P-006                 |
| Compare three retry designs and choose one | P-005 → P-003 → P-006 |

---

# Standard Routing

| User Intent                                    | Route                 |
| ---------------------------------------------- | --------------------- |
| Explain a concept                              | P-001                 |
| Summarize source material                      | P-002                 |
| Analyze a market / business / technical issue  | P-005                 |
| Make a decision or recommendation              | P-005 → P-003         |
| Write an email / article / proposal / PRD      | P-004                 |
| Build / debug / refactor / integrate / migrate | P-006                 |
| Summarize then analyze                         | P-002 → P-005         |
| Summarize, analyze, then decide                | P-002 → P-005 → P-003 |
| Analyze then write                             | P-005 → P-004         |
| Analyze, decide, then write                    | P-005 → P-003 → P-004 |
| Technical decision then implementation         | P-005 → P-003 → P-006 |
| Technical implementation then documentation    | P-006 → P-004         |

---

# Stage 1 MVP Implementation

Current implementation model:

| Layer           | Implementation                                                                |
| --------------- | ----------------------------------------------------------------------------- |
| Prompt Layer    | Seven markdown prompt files: P-000～P-006                                      |
| Routing Layer   | P-000 contains routing rules and engine chain logic                           |
| Execution Layer | One Custom GPT uses P-000 as system prompt and P-001～P-006 as knowledge files |

Current scope:

```text
Stage 1 MVP
```

P-000 simulates and synthesizes the specialist engine behavior.
P-001～P-006 are not independent runtime agents yet.

Future stages:

| Stage                    | Description                                 |
| ------------------------ | ------------------------------------------- |
| Stage 1 MVP              | One Custom GPT + prompt knowledge files     |
| Stage 2 Semi-Agent       | P-000 manually chains specialist prompts    |
| Stage 3 True Multi-Agent | Each engine becomes a separate agent or API |

---

# Repository Structure

```text
GoldenLevelSkyTeam/
├── P-000 Gold Orchestrator.md
├── P-001 Gold Explain Engine.md
├── P-002 Gold Summarizer.md
├── P-003 Gold Decision Engine.md
├── P-004 Gold Writing Engine.md
├── P-005 Gold Analysis Engine.md
├── P-006 Gold Dev Engine.md
├── GOLD_AGENT_TEAM_ARCHITECTURE.md
├── README.md
├── DESIGN_PRINCIPLES.md
├── SCORING_SYSTEM.md
├── COMPARISON_METHOD.md
├── CHANGELOG.md
└── tests/
    ├── ROUTING_TEST_SUITE.md
    ├── P-006_MODE_TEST_SUITE.md
    ├── P-006_MODE_TEST_REPORT.md
    ├── CORE_ENGINE_ALIGNMENT_TEST_SUITE.md
    └── CORE_ENGINE_ALIGNMENT_TEST_REPORT.md
```

---

# Test Coverage

| Test Suite                          | Purpose                                           | Result       |
| ----------------------------------- | ------------------------------------------------- | ------------ |
| ROUTING_TEST_SUITE.md               | Validates P-000 route selection and engine chains | 40/40 passed |
| P-006_MODE_TEST_SUITE.md            | Validates P-006 mode selection and escalation     | 18/18 passed |
| CORE_ENGINE_ALIGNMENT_TEST_SUITE.md | Validates P-001～P-005 boundaries and escalation   | 25/25 passed |

Current lock status:

```text
P-000 v2.2 locked · 40/40 passed
P-001–P-005 v1.1 locked · 25/25 passed
P-006 v3.3 locked · 18/18 passed
```

---

# Prompt Design Standard

Every prompt follows the same structure:

```text
Role
↓
Task
↓
Context
↓
Framework
↓
Constraints
↓
Output
↓
Quality Check
```

This improves consistency across different models and reduces routing ambiguity.

---

# Quality Standard

A Gold Agent Team prompt should satisfy:

* clear role
* explicit task
* enough context
* reusable framework
* strong constraints
* structured output
* quality check
* operating boundary
* escalation rules
* anti-patterns
* test coverage

---

# Goal

The goal is not to build a library with hundreds of prompts.

The goal is to build a compact, reliable, testable knowledge-work system.

Gold Agent Team turns:

```text
Information
↓
Understanding
↓
Key Points
↓
Insight
↓
Decision
↓
Output
↓
Technical Execution
↓
Outcome
```

If you do not know which prompt to use, start with P-000.

P-000 will route the task to the right engine or engine chain.
