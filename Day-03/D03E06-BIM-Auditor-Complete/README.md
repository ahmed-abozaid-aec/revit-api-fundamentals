# BIM Auditor Complete

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A combined reporting exercise that brings model inventory, wall checks, optional text updates and CSV output into one workflow.

Individual ITI Revit API course task · Day 03, task 06.

## What It Does

- Summarizes selected model categories and the document title.
- Checks all walls for missing Mark, missing Comments and unconnected height greater than 4 m.
- Offers optional blank-text fixes and exports one CSV record per wall.

## How It Works

1. Run the command in the project.
2. Choose report-only or missing-text fix mode when issues are found.
3. Review the overview, issue counts, successful-write count and exported wall report.

## Technical Highlights

- Model inventory
- Wall parameter QA
- Transaction boundaries
- CSV reporting

## Scope and Limitations

- Complete is the exercise name: the implemented checks do not constitute comprehensive BIM or standards validation.
- Height issues remain report-only and generated Marks are not guaranteed globally unique.
- Issue counts are pre-fix counts; file output follows any committed model changes.

**Model or data impact:** Optional fixes modify blank wall text parameters; reporting writes an external CSV file.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
