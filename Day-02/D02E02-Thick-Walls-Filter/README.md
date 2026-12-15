# Thick Walls Filter

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A parameter-filtering exercise that identifies wall instances whose type width exceeds 200 mm.

Individual ITI Revit API course task · Day 02, task 02.

## What It Does

- Applies a strictly-greater-than 200 mm threshold.
- Reports matching wall IDs, type names and widths.
- Limits individual display rows to 30 while retaining the full match count.

## How It Works

1. Run the command in a project with wall instances.
2. Review the matching count and listed wall types.

## Technical Highlights

- Type parameters
- Internal-unit comparisons
- Metric reporting

## Scope and Limitations

- The threshold is fixed and has no user input dialog.
- Walls exactly 200 mm wide are excluded; type width is used rather than measured local thickness.

**Model or data impact:** Read-only report; does not change the current selection or wall types.

## Validation and Evidence

![Result dialog in Revit: 367 walls thicker than 200 mm, top of the list](evidence/screenshots/result.png)

Recorded in Revit 2024 on 12 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
