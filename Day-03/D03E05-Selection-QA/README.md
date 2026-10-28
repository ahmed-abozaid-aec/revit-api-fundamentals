# Selection QA

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

An interactive wall QA exercise combining selected-element checks, optional text fixes and CSV reporting.

Individual ITI Revit API course task · Day 03, task 05.

## What It Does

- Checks selected walls for missing Mark, missing Comments and unconnected height greater than 4 m.
- Offers report-only mode or attempts to fill missing text parameters.
- Writes a CSV issue report, including a header-only report when no issues are found.

## How It Works

1. Pick the walls to inspect.
2. Review the detected issues and choose report-only or text-fix mode.
3. Read the operation counts and review the CSV report.

## Technical Highlights

- Interactive selection
- Rule-based checks
- Optional transactions
- Issue reporting

## Scope and Limitations

- The 4 m threshold is an exercise rule; height issues are not repaired.
- Generated Marks restart for each run and are not checked for global uniqueness.
- A CSV Fixed label for a text issue reflects requested fix mode, not confirmed success for each write; the successful-write count is separate.
- The report uses the original issue analysis rather than a post-fix re-audit.

**Model or data impact:** Report-only mode reads the model; fix mode updates eligible blank text parameters before writing CSV.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
