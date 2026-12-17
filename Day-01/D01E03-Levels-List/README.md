# Levels List

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A Revit reporting exercise that lists existing levels and their stored elevations.

Individual ITI Revit API course task · Day 01, task 03.

## What It Does

- Reports the number of levels and enumerates their names.
- Displays stored elevation values in internal feet to three decimal places.

## How It Works

1. Invoke the command with a project open.
2. Review level names and elevations in the result dialog.

## Technical Highlights

- Level collection
- Element properties
- Internal units

## Scope and Limitations

- Elevations are shown in internal feet rather than project display units.
- Collector order is retained; the list is not explicitly sorted by elevation.

**Model or data impact:** Reads existing levels without creating or changing them.

## Validation and Evidence

![Result dialog in Revit: 18 levels with their elevations](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
