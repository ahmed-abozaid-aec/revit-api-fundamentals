# Level Summary

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A level-based wall report that groups walls by their resolved base-level name.

Individual ITI Revit API course task · Day 02, task 04.

## What It Does

- Reports wall counts per level-name group.
- Calculates average wall curve length in metres.
- Sorts group names alphabetically and identifies unresolved level references.

## How It Works

1. Run the command in the active project.
2. Read the count and average-length summary for each populated group.

## Technical Highlights

- Level references
- Grouping and ordering
- Unit conversion

## Scope and Limitations

- Levels with no walls are absent because the report groups walls rather than enumerating all levels.
- Unavailable lengths contribute zero to the average.

**Model or data impact:** Reads walls and their level references.

## Validation and Evidence

![Result dialog in Revit: walls per level with their average length](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
