# Comments Stamper

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A document-wide parameter-update exercise that fills blank wall Comments with a dated review stamp.

Individual ITI Revit API course task · Day 02, task 03.

## What It Does

- Processes all wall instances in the active document.
- Fills blank Comments while preserving existing nonblank values.
- Reports stamped walls and parameters skipped because they are unavailable or not writable.

## How It Works

1. Invoke the command in the project to process.
2. The command attempts the blank-comment updates in one transaction.
3. Review the update and skip counts.

## Technical Highlights

- Writable parameter checks
- Transactions
- Preserving existing data

## Scope and Limitations

- The operation is document-wide rather than selection-based.
- Stamp wording and date format are fixed; there is no per-wall preview.

**Model or data impact:** Modifies blank wall Comments in one transaction.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
