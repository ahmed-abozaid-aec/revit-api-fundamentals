# Mark Fixer

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A wall-data cleanup exercise that fills missing Marks with sequential values and records the outcome in CSV.

Individual ITI Revit API course task · Day 02, task 06.

## What It Does

- Preserves existing nonblank Marks.
- Starts numbering after the highest parsed digit sequence found in existing wall Marks.
- Orders missing-Mark candidates by base-level elevation and element ID.
- Reports successful updates and skipped parameters.

## How It Works

1. Run the command in the project.
2. Blank writable Marks are numbered in a transaction.
3. Review the result counts and CSV change log.

## Technical Highlights

- Text parsing
- Ordering
- Parameter updates
- Post-update reporting

## Scope and Limitations

- Existing duplicate Marks are not repaired and the naming scheme is fixed.
- CSV writing follows the model commit, so a file-write failure does not undo completed model changes.

**Model or data impact:** Updates blank wall Marks and creates an external CSV log.

## Validation and Evidence

![Result dialog in Revit: 1160 walls checked, 1152 missing marks found and fixed](evidence/screenshots/result.png)

![First rows of the CSV file written in the same run](evidence/screenshots/csv.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
