# CHANGELOG

## Gold Agent Team v0.1 — Architecture Complete

- Marked Gold Agent Team v0.1 as Architecture Complete
- Locked P-000 Gold Orchestrator v2.2 after Routing Test Suite: 40/40 passed
- Locked P-001–P-005 v1.1 after Core Engine Alignment Test Suite: 25/25 passed
- Locked P-006 Gold Dev Engine v3.3 after P-006 Mode Test Suite: 18/18 passed
- Updated README.md to reflect the final seven-component architecture:
  - P-000 Orchestrator
  - P-001 Explain
  - P-002 Summarize
  - P-003 Decision
  - P-004 Writing
  - P-005 Analysis
  - P-006 Dev Execution
- Updated GOLD_AGENT_TEAM_ARCHITECTURE.md as the single source of truth
- Confirmed stable engine mapping:
  - P-001 = Explain
  - P-002 = Summarize
  - P-003 = Decision
  - P-004 = Writing
  - P-005 = Analysis
  - P-006 = Dev Execution
- Confirmed P-006 is execution exit, not technical entry
- Confirmed Stage 1 MVP execution model:
  - One Custom GPT
  - P-000 as orchestrator
  - P-001–P-006 as specialist knowledge files
- Added and externalized test suites and reports under `/tests`
- Confirmed test coverage:
  - `/tests/ROUTING_TEST_SUITE.md`: 40/40 passed
  - `/tests/P-006_MODE_TEST_SUITE.md`: 18/18 passed
  - `/tests/CORE_ENGINE_ALIGNMENT_TEST_SUITE.md`: 25/25 passed
- Repository status: ready for final audit

## P-001–P-005 v1.1 — Core Engine Alignment

- Added Metadata blocks to P-001 through P-005
- Added Operating Boundary sections to clarify each engine's scope
- Added explicit Framework sections aligned with the standard prompt structure
- Aligned output headers with P-000 v2.2 using "Prompt Used"
- Added Escalation Rules for cross-engine routing
- Added Anti-Patterns to prevent engine role confusion
- Added Changelog sections to each engine file
- Confirmed Stage 1 MVP compatibility
- Confirmed stable engine mapping:
  - P-001 = Explain
  - P-002 = Summarize
  - P-003 = Decision
  - P-004 = Writing
  - P-005 = Analysis
- Core Engine Alignment Test Suite: 25/25 passed
- Locked P-001–P-005 v1.1 after boundary, escalation, framework, and mapping validation

## P-006 v3.3 — Execution Boundary Alignment

- Added Operating Boundary: P-006 is execution exit, not technical entry
- Aligned P-006 with P-000 v2.2
- Added complete 6-mode structure: Build / Debug / Refactor / Design / Integrate / Migrate
- Added Mode Router
- Added Design Guardrail aligned with P-000 v2.2
- Added Input Contract and Output Contract
- Added Escalation Rules for unresolved analysis or decision needs
- Fixed old upstream references in Spec-first and Quality Gate sections
- Added SAP / ABAP / BTP domain profile
- Added Integration and Migration-specific enterprise checks
- Added P-006 mode test examples

## P-000 v2.2 — Architecture Alignment Complete

- Renamed output label from "Engine Used" to "Prompt Used"
- Added Framework and Quality Check fields to Engine Brief Template
- Added Stage 1 MVP Operating Context
- Confirmed engine mapping: P-003 = Decision, P-004 = Writing, P-005 = Analysis
- Confirmed P-006 is execution exit, not technical entry
- Confirmed Design Guardrail
- Routing Regression Test Suite: 40/40 passed
- Extracted embedded regression tests to `/tests/ROUTING_TEST_SUITE.md`

## P-000 v2.1 — Routing Core Fix

- Fixed P-003 / P-004 / P-005 engine mapping mismatch
- Updated The Five Engines to The Six Engines
- Added Build Mode definition
- Added Pure Implementation Gate (Step 2A)
- Added Upstream Technical Reasoning Gate (Step 2B)
- Added full P-006 routing: Build / Debug / Refactor / Design / Integrate / Migrate
- Added P-001 Depth Level + Mode selector
- Added P-005 Analysis Depth selector
- Changed 3-engine hard limit to soft orchestration limit
- Added P-006 Design Guardrail
- Passed Routing Regression Test Suite: 40/40
