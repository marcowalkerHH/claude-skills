# retrospectives:complete-sprint

Generate a comprehensive sprint retrospective by synthesizing data from all completed epics in the sprint, surfacing wins, challenges, and prioritized action items across six review tracks.

---

## Overview

The agent locates all completed epics for the sprint (by sprint number or Confluence folder path), reads each epic's overview document, implementation plan, and completion report in parallel, then runs six analysis tracks simultaneously: Engineering Excellence, Quality Assurance, Security & Compliance, Product & UX, DevOps & Infrastructure, and Process & Collaboration. Findings are synthesized into a unified retrospective with executive summary, epic breakdown, what-went-well / needs-improvement sections per track, prioritized action items (critical/high/medium/deferred), patterns and insights, a metrics dashboard, and next-sprint recommendations. The retrospective is reviewed with the user before publication to Confluence under `/Retrospectives/Sprint {sprint}/`.

## Inputs

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `sprint` | string | yes | Sprint number (e.g., `1`) or Confluence folder path (e.g., `/Epics/Complete/Sprint 1/`) |

## Outputs

| Name | Type | Description |
|------|------|-------------|
| `retrospective-document` | url | Published Confluence retrospective at `/Retrospectives/Sprint {sprint}/` |
| `retrospective-report` | report | Six-track synthesis: wins, challenges, action items, patterns, metrics dashboard, next-sprint recommendations |

## Prerequisites

- All sprint epics completed via `retrospectives:complete-epic`
- Epic documents (overviews, implementation plans, completion reports) accessible in Confluence
- Confluence access configured

## Next Steps

The retrospective closes the sprint. Action items captured in the report feed into the next sprint's planning. The workflow cycle restarts with `feature-forge` reading the now-current system description (updated by each `complete-epic` invocation during the sprint).
