# Element Counter

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A model-inventory exercise that summarizes six element groups in the active Revit document.

Individual ITI Revit API course task · Day 01, task 02.

## What It Does

- Counts levels, walls, wall types, door instances, window instances and room instances.
- Shows each count and the sum of the six listed groups.

## How It Works

1. Run the command in an active project.
2. Review the category and class counts in a single dialog.

## Technical Highlights

- Filtered element collection
- Classes and categories
- Element instances and types

## Scope and Limitations

- The displayed total covers the listed groups, not every element in the model.
- The scope is the active document; links, view-specific filtering and selection filtering are not included.

**Model or data impact:** Read-only model inventory.

## Validation and Evidence

![Result dialog in Revit: 18 levels, 1160 walls, 69 wall types, 142 doors, 106 windows and 54 rooms](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
