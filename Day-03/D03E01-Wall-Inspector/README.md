# Wall Inspector

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

An interactive wall-inspection command that turns one picked wall into a concise parameter report.

Individual ITI Revit API course task · Day 03, task 01.

## What It Does

- Restricts picking to wall elements.
- Reports type, thickness, length, area, unconnected height, level, Mark and Comments.
- Converts dimensional values to metric units.

## How It Works

1. Start the command and pick a wall.
2. Read the wall summary; Escape cancels the selection.

## Technical Highlights

- Selection filters
- Parameter access
- User cancellation

## Scope and Limitations

- The report covers one picked wall and does not export a file.
- Missing numeric values are displayed as zero; reported height is parameter-based.

**Model or data impact:** Reads the selected wall without modifying it.

## Validation and Evidence

![Result dialog in Revit: type, size, level, Mark and Comments of one picked wall](evidence/screenshots/result.png)

Recorded in Revit 2024 on 12 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
