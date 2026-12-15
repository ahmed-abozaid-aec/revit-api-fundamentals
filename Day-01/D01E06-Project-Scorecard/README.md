# Project Scorecard

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A descriptive model snapshot combining project identity, selected element counts and simple ratios.

Individual ITI Revit API course task · Day 01, task 06.

## What It Does

- Summarizes levels, walls, doors, windows, rooms and wall types.
- Calculates doors and openings per 100 walls, plus total rooms divided by total levels.
- Handles zero wall and level counts without division errors.

## How It Works

1. Invoke the command in the active project.
2. Review the inventory and ratio summary together.

## Technical Highlights

- Combined collectors
- Aggregation
- Defensive numeric calculations

## Scope and Limitations

- The scorecard contains descriptive metrics, not a BIM quality score or standards-compliance assessment.
- The rooms-per-level figure is an aggregate ratio rather than an analysis of actual room assignments.

**Model or data impact:** Reads model information only.

## Validation and Evidence

![Result dialog in Revit: counts and ratios, 21.5 openings per 100 walls](evidence/screenshots/result.png)

Recorded in Revit 2024 on 12 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
