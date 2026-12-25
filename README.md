# Revit API Exercises

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square)
![Revit API 2024](https://img.shields.io/badge/Revit%20API-2024-186BFF?style=flat-square)
![TaskDialog](https://img.shields.io/badge/UI-TaskDialog-5C2D91?style=flat-square)
![17 exercises](https://img.shields.io/badge/exercises-17-0a357f?style=flat-square)

Seventeen small Revit add-ins, from reading the model to updating parameters, working with a selection and creating elements.

*Individual coursework. ITI BIM Automation Development Track, three-day Revit API course. Shown in Revit 2024.*

![Seven of the 17 exercises running in Revit: counts, comments and marks written to walls, a new wall grid, and a check of picked walls](evidence/screenshots/revit-api-exercises-demo.gif)

**[▶ Watch the 3-minute walkthrough on YouTube](https://youtu.be/3PRJaifq7bA)**: all 17 exercises running live in Revit 2024.

**[Read the full case study](https://ahmed-abozaid-aec.github.io/revit-api-exercises/)** on the portfolio website.

## Exercises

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

The final task of the course, BIM Auditor, has its own repository: [revit-bim-auditor](https://github.com/ahmed-abozaid-aec/revit-bim-auditor).

## How it was checked

Every result picture comes from one run of all 17 exercises in Revit 2024 on 17 December 2026 (Autodesk Snowdon Towers sample model). The model already held the 8 walls of an earlier Wall Grid run, so it counts 1,160 walls instead of the original 1,152. The Wall Grid 3D view is from an earlier run on 12 December 2026 in the same setup.

## Limits

- Training exercises with fixed rules, not configurable tools.
- All run in the active document only; linked models are not read.
- Each exercise page states its own limits.

---

[Ahmed Abozaid](https://github.com/ahmed-abozaid-aec) · BIM Developer · [Portfolio](https://ahmed-abozaid-aec.github.io/) · Project documentation only. Source code is not included.
