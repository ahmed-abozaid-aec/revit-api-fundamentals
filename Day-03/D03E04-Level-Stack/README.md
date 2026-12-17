# Level Stack

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A level-generation exercise that extends the current building levels by a fixed three-level stack.

Individual ITI Revit API course task · Day 03, task 04.

## What It Does

- Finds the highest existing level.
- Creates three new levels at successive 3.2 m intervals above it.
- Names the new levels `Level Stack 01` to `Level Stack 03` and adds a suffix when a name is already taken.

## How It Works

1. Invoke the command in a project containing at least one level.
2. Review the three newly created names and metric elevations.

## Technical Highlights

- Level creation
- Elevation ordering
- Unique naming
- Transactions

## Scope and Limitations

- The level count and spacing are fixed.
- Creates levels only; floor plans, floors and building components are not generated.

**Model or data impact:** Commits three new levels to the model.

## Validation and Evidence

![Result dialog in Revit: top level Parapet 2, 3 levels created at 24.79, 27.99 and 31.19 m](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
