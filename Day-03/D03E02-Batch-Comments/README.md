# Batch Comments

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A selection-based parameter-update command for stamping blank Comments on selected walls.

Individual ITI Revit API course task · Day 03, task 02.

## What It Does

- Uses the existing Revit selection and ignores selected elements that are not walls.
- Preserves nonblank Comments and skips unavailable or read-only parameters.
- Reports update and skip counts.

## How It Works

1. Select one or more walls before invoking the command.
2. Run the command to fill blank Comments with the dated stamp.
3. Review the result summary.

## Technical Highlights

- Current selection
- Filtered batch updates
- Transactions

## Scope and Limitations

- Does not start a new interactive pick and requires at least one selected wall.
- The stamp is fixed; this is not a general-purpose parameter editor.

**Model or data impact:** Updates Comments on eligible selected walls only.

## Validation and Evidence

![Result dialog in Revit: 15 selected walls, 15 stamped, 0 skipped, comment text Checked with the date](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
