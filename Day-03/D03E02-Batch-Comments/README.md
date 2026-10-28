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

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
