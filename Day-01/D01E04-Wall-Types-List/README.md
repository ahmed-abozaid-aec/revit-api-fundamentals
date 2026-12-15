# Wall Types List

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A small Revit command for inspecting the wall-type definitions available in a project.

Individual ITI Revit API course task · Day 01, task 04.

## What It Does

- Counts wall-type definitions.
- Displays their names as a numbered list.

## How It Works

1. Run the command in the project to inspect.
2. Review the available wall-type names.

## Technical Highlights

- Type collection
- Wall types versus instances
- Report formatting

## Scope and Limitations

- Unused definitions can appear in the report.
- It does not calculate usage counts, layer composition, materials or wall-instance quantities.

**Model or data impact:** Reads type definitions only.

## Validation and Evidence

![Result dialog in Revit: the 69 wall types, top of the list](evidence/screenshots/result.png)

Recorded in Revit 2024 on 12 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
