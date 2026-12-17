# Comments Stamper

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A document-wide parameter-update exercise that fills blank wall Comments with a dated review stamp.

Individual ITI Revit API course task · Day 02, task 03.

## What It Does

- Processes all wall instances in the active document.
- Fills blank Comments while preserving existing nonblank values.
- Reports stamped walls and parameters skipped because they are unavailable or not writable.

## How It Works

1. Invoke the command in the project to process.
2. The command attempts the blank-comment updates in one transaction.
3. Review the update and skip counts.

## Technical Highlights

- Writable parameter checks
- Transactions
- Preserving existing data

## Scope and Limitations

- The operation is document-wide rather than selection-based.
- Stamp wording and date format are fixed; there is no per-wall preview.

**Model or data impact:** Modifies blank wall Comments in one transaction.

## Validation and Evidence

![Result dialog in Revit: 1160 walls checked, 1152 stamped, 8 skipped because they already had a comment](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
