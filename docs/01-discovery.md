# Discovery: AI-Driven COBOL Analysis

At the Optimized maturity level, discovery is fully automated. Claude Code ingests raw COBOL source and produces structured analysis artifacts without manual reverse-engineering.

## Inputs

| Artifact | Extension | What it contains |
|---|---|---|
| COBOL programs | `.cbl` | Business logic, procedure divisions, data definitions |
| Copybooks | `.cpy` | Shared record layouts and data structures |
| JCL scripts | `.jcl` | Job control: execution order, file dependencies, step sequencing |
| VSAM definitions | `.vsam` / catalog entries | File organization, key fields, record structure |

## Outputs (Auto-Generated)

### 1. Dependency Map
A graph of which programs call which, which copybooks are shared, and which VSAM files are read/written by each job. Produced as a Mermaid `graph TD` diagram and a machine-readable JSON edge list.

### 2. Business Rules Document
Plain-language extraction of every `IF`, `EVALUATE`, and `PERFORM` branch rewritten as human-readable business rules. Format: `RULE-<id>: <condition> → <outcome>`. Used to validate that converted Java preserves intent.

### 3. Data Flow Diagram
Per-program flow showing data sources → transformations → outputs. Covers file I/O, in-memory working storage mutations, and inter-program data passing via `CALL` linkage.

### 4. Technical Debt Report
Scored inventory of: dead code (unreachable paragraphs), duplicated copybook logic, hardcoded literals (dates, limits, codes), and undocumented `ALTER` statements. Each item flagged with effort estimate and migration risk.

### 5. Initial Java Translation Draft
A compilable skeleton: package structure, class stubs, method signatures mapped from COBOL paragraphs, and `TODO` markers at every construct requiring human review (see [conversion patterns](02-conversion-patterns.md)).

## Human vs. AI Ownership

| Activity | Owner |
|---|---|
| Running scans and generating all five outputs above | AI (Claude Code) |
| Reviewing business rules for domain accuracy | Human |
| Resolving ambiguous `ALTER`/`GO TO` control flow | Human |
| Approving modernization proposals and prioritization | Human |
| Routine structural conversion (loops, conditions, I/O) | AI |
| Auto-generating compliance updates on regulation change | AI |

## Proactive Scan Triggers

Scans run automatically on:
- **Scheduled** — nightly full-repo scan; produces delta report vs. prior run
- **Code change** — any commit touching `src/cobol/` triggers targeted re-scan of changed programs and their dependents
- **Regulatory event** — tagged regulatory-change commits trigger a focused compliance-impact scan across all affected modules

## ROI Proposal Format

Each auto-generated modernization candidate includes:

```
Module:          ACCTPAY.cbl
Lines of code:   1,842
Estimated effort: 4 sprints (AI-assisted)
Migration risk:   Medium (3 ALTER statements, 1 undocumented VSAM key)
Business value:   High (accounts payable critical path, blocks cloud deployment)
Recommendation:  Convert to Spring Batch job — batch-to-streaming pattern applicable
```

Candidates are ranked by `business_value / (effort × risk)` and delivered as a sortable Markdown table in `reports/modernization-proposals.md`.
