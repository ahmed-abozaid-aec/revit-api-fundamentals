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

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
