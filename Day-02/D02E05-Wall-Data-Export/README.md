# Wall Data Export

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A Revit-to-CSV reporting exercise that extracts a structured wall dataset for external review.

Individual ITI Revit API course task · Day 02, task 05.

## What It Does

- Exports wall identity, type, dimensions, level, Mark and Comments.
- Converts lengths, widths and areas into metric units.
- Reports the exported row count and generated file location.

## How It Works

1. Invoke the export command in the project.
2. The command collects wall records and writes a CSV report.
3. Review the resulting dataset outside Revit.

## Technical Highlights

- Parameter extraction
- CSV formatting
- Metric data exchange

## Scope and Limitations

- The output destination is fixed in the implementation and requires write access.
- Missing numeric values become zero; height is the unconnected-height parameter.
- The output is CSV rather than an Excel workbook.

**Model or data impact:** Leaves the model unchanged and writes an external CSV file.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
