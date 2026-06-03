---
name: poc-document-writer
description: Create complete PoC document packages for technical feasibility validation, including PoC overview, problem definition, scope, success/failure criteria, technical review, architecture, experiment plan, risks, task list, result report, and productization decision documents. Use when Codex is asked to write, generate, review, or structure PoC documents, Proof of Concept plans, technical validation docs, feature feasibility test documents, implementation feasibility plans, or PoC deliverables for startups or product teams.
---

# PoC Document Writer

## Overview

Use this skill to produce practical PoC documentation that helps a team decide whether a feature or technical approach is feasible enough to continue, change, or stop.

PoC documents must separate technical feasibility from customer demand. A PoC can prove "we can build this," but it does not prove "customers want this."

## Workflow

1. Clarify the PoC target: feature, technology, integration, model, workflow, or architecture.
2. Identify the technical uncertainty that must be resolved before product development.
3. Define the PoC scope and explicit exclusions.
4. Set measurable success and failure criteria before implementation.
5. Write the minimum document set needed for the user's stage.
6. Include decision gates: proceed, run another PoC, change approach, defer, or stop.
7. If the user asks for files, create Markdown files with clear names in the requested location or current project.

## Document Set

Default to a compact but complete package unless the user asks for only one document:

- `PoC_개요서.md`
- `문제_정의서.md`
- `PoC_범위_정의서.md`
- `PoC_성공_실패_기준.md`
- `기술_검토서.md`
- `PoC_아키텍처_설계서.md`
- `PoC_실험_계획서.md`
- `PoC_리스크_관리.md`
- `PoC_개발_작업_목록.md`
- `PoC_결과_보고서.md`
- `제품화_전환_판단서.md`

For early ideation, generate only the first four documents unless the user asks for a full package.

For an ongoing or completed PoC, include result report and productization decision sections.

## Writing Rules

- Write in the user's language.
- Use concrete, measurable criteria rather than vague claims like "works well."
- Use tables for scope, metrics, risks, tasks, and decisions.
- Mark unknowns as `TBD` instead of inventing facts.
- Do not overbuild PRD-style product requirements unless the user asks.
- Keep PoC scope focused on technical feasibility, not full MVP delivery.
- Include security, privacy, cost, external dependency, and operational risks when relevant.
- When the feature touches current laws, third-party API policies, prices, or model capabilities, verify current facts before writing definitive claims.

## Clarifying Questions

If key details are missing and a reasonable assumption would be risky, ask up to three questions:

- What feature or technical capability should this PoC validate?
- What is the target environment or tech stack?
- What measurable success criteria matter most: accuracy, latency, cost, reliability, integration success, or security?

If the user wants immediate output, proceed with stated assumptions and label them clearly.

## Reference Templates

Use `references/poc-templates.md` for document templates, checklist items, and section-level guidance. Load it when generating full documents or when the user asks for detailed templates.
