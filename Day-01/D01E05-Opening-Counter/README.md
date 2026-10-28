# Opening Counter

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A category-based count of door and window instances, presented as a simple openings summary.

Individual ITI Revit API course task · Day 01, task 05.

## What It Does

- Counts placed door and window instances separately.
- Displays their combined total.

## How It Works

1. Run the command in an active project.
2. Review doors, windows and their combined count.

## Technical Highlights

- Category filters
- Instance filtering
- Aggregate reporting

## Scope and Limitations

- Openings here means doors plus windows; geometric penetrations, shafts and generic voids are outside the scope.
- No host, phase, linked-model or view filter is applied.

**Model or data impact:** Read-only counting; no openings are created.

## Validation and Evidence

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
