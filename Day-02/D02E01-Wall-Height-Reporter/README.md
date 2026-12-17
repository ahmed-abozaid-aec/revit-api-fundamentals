# Wall Height Reporter

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A wall-parameter report that converts readable unconnected-height values into metres and summarizes their distribution.

Individual ITI Revit API course task · Day 02, task 01.

## What It Does

- Lists up to 20 wall height records.
- Calculates minimum, maximum and average across all readable heights.
- Reports when no readable height values are available.

## How It Works

1. Run the command against the active project.
2. Review individual wall heights and overall statistics.

## Technical Highlights

- Parameter access
- Metric conversion
- Filtering missing values
- Aggregation

## Scope and Limitations

- Uses the unconnected-height parameter, which is not a geometric measurement of every constrained or attached wall.
- Unavailable heights are excluded; individual detail lines are limited to 20.

**Model or data impact:** Reads wall parameters without model edits.

## Validation and Evidence

![Result dialog in Revit: wall heights in metres, top of the report](evidence/screenshots/result.png)

Recorded in Revit 2024 on 17 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
