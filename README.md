# ITI Revit API Fundamentals

**C# · Revit API · Model data · Transactions · CSV reporting**

**Demo video:** [all 17 exercises run live in Revit 2024 (2:49)](https://youtu.be/3PRJaifq7bA) · **Case study:** [Revit API exercises](https://ahmed-abozaid-aec.github.io/revit-api-exercises/)

![Seven of the 17 exercises running in Revit: counts, comments and marks written to walls, a new wall grid, and a check of picked walls](evidence/screenshots/revit-api-exercises-demo.gif)

## Overview

Seventeen individual exercises from the three-day ITI Revit API course, progressing from model reporting to parameter updates, selection workflows and transaction-based creation.

The collection keeps small training exercises together. Each linked page explains the implemented behaviour and its boundaries, so layout prototypes and active application features remain easy to distinguish.

## Exercise Index

### Day 01 — Read and summarize the model

| Exercise | What it demonstrates |
|---|---|
| [01. Hello Project](Day-01/D01E01-Hello-Project/README.md) | Revit document access, Project metadata, TaskDialog reporting |
| [02. Element Counter](Day-01/D01E02-Element-Counter/README.md) | Filtered element collection, Classes and categories, Element instances and types |
| [03. Levels List](Day-01/D01E03-Levels-List/README.md) | Level collection, Element properties, Internal units |
| [04. Wall Types List](Day-01/D01E04-Wall-Types-List/README.md) | Type collection, Wall types versus instances, Report formatting |
| [05. Opening Counter](Day-01/D01E05-Opening-Counter/README.md) | Category filters, Instance filtering, Aggregate reporting |
| [06. Project Scorecard](Day-01/D01E06-Project-Scorecard/README.md) | Combined collectors, Aggregation, Defensive numeric calculations |

### Day 02 — Filter, report and update parameters

| Exercise | What it demonstrates |
|---|---|
| [01. Wall Height Reporter](Day-02/D02E01-Wall-Height-Reporter/README.md) | Parameter access, Metric conversion, Filtering missing values |
| [02. Thick Walls Filter](Day-02/D02E02-Thick-Walls-Filter/README.md) | Type parameters, Internal-unit comparisons, Metric reporting |
| [03. Comments Stamper](Day-02/D02E03-Comments-Stamper/README.md) | Writable parameter checks, Transactions, Preserving existing data |
| [04. Level Summary](Day-02/D02E04-Level-Summary/README.md) | Level references, Grouping and ordering, Unit conversion |
| [05. Wall Data Export](Day-02/D02E05-Wall-Data-Export/README.md) | Parameter extraction, CSV formatting, Metric data exchange |
| [06. Mark Fixer](Day-02/D02E06-Mark-Fixer/README.md) | Text parsing, Ordering, Parameter updates |

### Day 03 — Interact with selections, create elements and combine QA workflows

| Exercise | What it demonstrates |
|---|---|
| [01. Wall Inspector](Day-03/D03E01-Wall-Inspector/README.md) | Selection filters, Parameter access, User cancellation |
| [02. Batch Comments](Day-03/D03E02-Batch-Comments/README.md) | Current selection, Filtered batch updates, Transactions |
| [03. Wall Grid](Day-03/D03E03-Wall-Grid/README.md) | Line geometry, Metric inputs, Element creation |
| [04. Level Stack](Day-03/D03E04-Level-Stack/README.md) | Level creation, Elevation ordering, Unique naming |
| [05. Selection QA](Day-03/D03E05-Selection-QA/README.md) | Interactive selection, Rule-based checks, Optional transactions |

The final task of the course, BIM Auditor, is kept in its own repository: [revit-bim-auditor](https://github.com/ahmed-abozaid-aec/revit-bim-auditor).

## Development Context

Individual ITI coursework by Ahmed Abozaid. This is a fundamentals collection, with scope defined per exercise; it is not presented as a production platform or a standards-compliance suite.

## Validation and Evidence

Descriptions have been checked against the available implementation. Every result picture comes from one run of all 17 exercises in Revit 2024 on 17 December 2026 (Autodesk Snowdon Towers sample model). The model already held the 8 walls of an earlier Wall Grid run, so it counts 1,160 walls instead of the original 1,152. The Wall Grid 3D view is from an earlier run on 12 December 2026 in the same setup. The individual pages state the important limitations.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · Source-free portfolio collection. Implementation files and source history are not included.
