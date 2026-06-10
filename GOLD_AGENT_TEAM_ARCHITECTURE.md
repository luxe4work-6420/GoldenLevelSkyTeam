# Gold Agent Team Architecture v0.1

## Status

**Architecture Complete**

Gold Agent Team v0.1 has completed the first architecture alignment cycle.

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

# 1. Core Positioning

Gold Agent Team 不是一堆 prompt 的集合，而是一個由 **P-000 Gold Orchestrator** 調度的知識工作系統。

一句話：

> **P-000 負責判斷任務、選擇引擎、安排流程、合成答案；P-001～P-006 負責各自專業能力。**

Gold Agent Team 的目標不是收集大量模板，而是建立一套：

* 可路由
* 可測試
* 可維護
* 可擴展
* 可持續產生高品質輸出

的知識工作與技術執行系統。

---

# 2. Team Architecture

```text
P-000 Gold Orchestrator（領袖 / 路由 / 調度 / 合成）
├── P-001 Gold Explain Engine      — 資訊 → 理解
├── P-002 Gold Summarizer          — 資訊 → 重點
├── P-003 Gold Decision Engine     — 洞察 → 選擇
├── P-004 Gold Writing Engine      — 思考 → 輸出
├── P-005 Gold Analysis Engine     — 資訊 → 洞察
└── P-006 Gold Dev Engine          — 需求 → 技術產物
```

---

# 3. Locked Engine Mapping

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

This mapping is the architectural baseline for P-000 routing, README, test suites, and future agent expansion.

---

# 4. Three-Layer Implementation Architecture

## Layer 1: Prompt Layer

The system currently uses seven prompt files:

```text
GoldenLevelSkyTeam/
├── P-000 Gold Orchestrator.md
├── P-001 Gold Explain Engine.md
├── P-002 Gold Summarizer.md
├── P-003 Gold Decision Engine.md
├── P-004 Gold Writing Engine.md
├── P-005 Gold Analysis Engine.md
└── P-006 Gold Dev Engine.md
```

Each prompt follows the standard structure:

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

Additional alignment sections now included:

* Metadata
* Operating Boundary
* Escalation Rules
* Anti-Patterns
* Changelog

---

## Layer 2: Routing Layer

P-000 contains the routing logic.

At Stage 1 MVP, routing is embedded inside P-000 rather than stored as a separate config file.

Core routing:

| User Intent                                    | Route                 |
| ---------------------------------------------- | --------------------- |
| 解釋 / 教學 / 理解概念                                 | P-001                 |
| 摘要 / 整理 / 會議紀錄 / Email / PDF                   | P-002                 |
| 分析 / 研究 / 市場 / 競品 / 趨勢                         | P-005                 |
| 選擇 / 推薦 / 策略決策 / 職涯決策                          | P-005 → P-003         |
| 寫作 / Email / 文章 / 提案 / PRD                     | P-004                 |
| 純技術實作 / Debug / Refactor / Integrate / Migrate | P-006                 |
| 技術選型後建置                                        | P-005 → P-003 → P-006 |
| 技術文件                                           | P-006 → P-004         |
| 研究後寫報告                                         | P-005 → P-004         |
| 摘要後分析再決策                                       | P-002 → P-005 → P-003 |

---

## Layer 3: Execution Layer

Current execution model:

| Stage                    | Implementation                                                       | Status  |
| ------------------------ | -------------------------------------------------------------------- | ------- |
| Stage 1 MVP              | One Custom GPT. System Prompt = P-000. Knowledge Files = P-001～P-006 | Current |
| Stage 2 Semi-Agent       | P-000 manually chains specialist prompts                             | Future  |
| Stage 3 True Multi-Agent | Each engine becomes an independent agent / API                       | Future  |

Current mode:

```text
Stage 1 MVP
```

In Stage 1:

* P-000 acts as the orchestrator inside a single Custom GPT
* P-001～P-006 are specialist prompt knowledge files
* P-000 routes, simulates, and synthesizes specialist behavior
* Engines are not separate runtime agents yet

---

# 5. P-006 Boundary Rule

P-006 is special because it handles technical execution.

But:

```text
P-006 is the execution exit, not the technical entry point.
```

Correct rule:

```text
Technical ≠ P-006

Pure Implementation = P-006

Technical Decision + Implementation = P-005 → P-003 → P-006
```

P-006 should only run directly when the task is already ready for execution.

---

## Pure Implementation Criteria

A task can go directly to P-006 only when:

| Condition                                                                 |
| ------------------------------------------------------------------------- |
| 技術棧已確定                                                                    |
| 不需要比較方案                                                                   |
| 不需要做決策                                                                    |
| 不需要分析 trade-off                                                           |
| 使用者已經知道要做什麼                                                               |
| 目標是產出 code / patch / setup / integration / migration / technical artifact |

---

## P-006 Examples

| Input                      | Correct Route         |
| -------------------------- | --------------------- |
| 幫我建立 React + Vite 專案       | P-006                 |
| React vs Vue 選一個，然後建專案     | P-005 → P-003 → P-006 |
| 幫我修這段錯誤                    | P-006 Debug           |
| REST vs GraphQL 選完幫我設計 API | P-005 → P-003 → P-006 |
| 幫我設計 webhook retry 機制      | P-006 Design          |
| 比較三種 webhook retry 設計，選一種  | P-005 → P-003 → P-006 |
| 幫我寫一封信給客戶解釋 API 延期         | P-004                 |
| 根據這段 API 實作寫開發文件           | P-006 → P-004         |

---

# 6. Standard Engine Chains

## Single-Engine Routes

| Task Type                | Route |
| ------------------------ | ----- |
| Explanation only         | P-001 |
| Summary only             | P-002 |
| Analysis only            | P-005 |
| Writing only             | P-004 |
| Pure technical execution | P-006 |

---

## Multi-Engine Routes

| Task Type                                   | Route                 |
| ------------------------------------------- | --------------------- |
| Decision                                    | P-005 → P-003         |
| Summary then analysis                       | P-002 → P-005         |
| Summary then decision                       | P-002 → P-005 → P-003 |
| Analysis then writing                       | P-005 → P-004         |
| Decision then writing                       | P-005 → P-003 → P-004 |
| Explanation then decision                   | P-001 → P-005 → P-003 |
| Technical decision then implementation      | P-005 → P-003 → P-006 |
| Technical implementation then documentation | P-006 → P-004         |

---

# 7. Version Governance

## Locked Versions

| Component | Version | Lock Reason                                           |
| --------- | ------: | ----------------------------------------------------- |
| P-000     |    v2.2 | Architecture alignment complete, routing 40/40 passed |
| P-001     |    v1.1 | Metadata + boundary + framework aligned               |
| P-002     |    v1.1 | Metadata + boundary + framework aligned               |
| P-003     |    v1.1 | Decision mapping confirmed                            |
| P-004     |    v1.1 | Writing mapping confirmed                             |
| P-005     |    v1.1 | Analysis mapping confirmed                            |
| P-006     |    v3.3 | Execution boundary + mode router aligned              |

---

## Change Rules

Do not modify locked engines unless one of the following occurs:

* a regression test fails
* a mapping inconsistency appears
* a routing boundary is violated
* a mode is missing
* a major architecture decision changes
* a new Stage 2 / Stage 3 implementation requires changes

All behavior-changing modifications must update:

```text
CHANGELOG.md
```

and must run the relevant test suite.

---

# 8. Test Strategy

Gold Agent Team uses three main test suites.

| Test Suite                                   | Purpose                                           | Result       |
| -------------------------------------------- | ------------------------------------------------- | ------------ |
| `/tests/ROUTING_TEST_SUITE.md`               | Validates P-000 route selection and engine chains | 40/40 passed |
| `/tests/P-006_MODE_TEST_SUITE.md`            | Validates P-006 mode selection and escalation     | 18/18 passed |
| `/tests/CORE_ENGINE_ALIGNMENT_TEST_SUITE.md` | Validates P-001～P-005 boundaries and escalation   | 25/25 passed |

Test reports:

| Report                                        | Purpose                                          |
| --------------------------------------------- | ------------------------------------------------ |
| `/tests/P-006_MODE_TEST_REPORT.md`            | Records P-006 18/18 mode test results            |
| `/tests/CORE_ENGINE_ALIGNMENT_TEST_REPORT.md` | Records P-001～P-005 25/25 alignment test results |

Current test status:

```text
P-000 v2.2 locked · 40/40 passed
P-001–P-005 v1.1 locked · 25/25 passed
P-006 v3.3 locked · 18/18 passed
```

---

# 9. Repository Structure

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

# 10. Success Criteria

Gold Agent Team v0.1 is successful when:

| Metric               | Standard                                                     |
| -------------------- | ------------------------------------------------------------ |
| Routing Accuracy     | Routing test ≥ 95%                                           |
| P-006 Over-trigger   | Technical decisions are not directly routed to P-006         |
| Core Engine Boundary | P-001～P-005 do not replace each other                        |
| Output Consistency   | Every response uses `Prompt Used`                            |
| Chain Clarity        | Multi-engine tasks clearly show the route                    |
| Test Coverage        | Routing, core alignment, and P-006 mode tests exist          |
| Usability            | User can get the right output without knowing engine details |

Current result:

| Metric                | Result   |
| --------------------- | -------- |
| Routing Accuracy      | 40/40    |
| P-006 Mode Accuracy   | 18/18    |
| Core Engine Alignment | 25/25    |
| Architecture Status   | Complete |

---

# 11. Future Roadmap

## Stage 1 MVP

Status: Current.

Goal:

* stabilize prompt files
* stabilize routing
* maintain test coverage
* use one Custom GPT as execution surface

---

## Stage 2 Semi-Agent

Goal:

* allow P-000 to explicitly chain specialist engines
* preserve intermediate outputs
* support more complex workflows
* improve traceability

Example:

```text
P-002 Summary
↓
P-005 Analysis
↓
P-003 Decision
↓
P-004 Written Deliverable
```

---

## Stage 3 True Multi-Agent

Goal:

* separate each engine into an independent agent or API
* P-000 becomes a real orchestrator
* support state, memory, handoff, retries, and verification
* introduce real execution layer for P-006

Risks:

* higher cost
* harder debugging
* state management complexity
* routing drift
* agent disagreement

Do not move to Stage 3 until Stage 1 and Stage 2 are stable.

---

# 12. Final Principle

Gold Agent Team v0.1 is not trying to look like a multi-agent system.

It is trying to become a reliable knowledge-work system first.

The correct maturity path is:

```text
Reliable routing
↓
Stable specialist boundaries
↓
Tested engine chains
↓
Semi-agent orchestration
↓
True multi-agent execution
```

Final rule:

> **Do not add more agents until the current seven components remain stable under tests.**
