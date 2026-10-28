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

This page describes the reviewed implementation. Visual evidence is planned: screenshots and, where interaction benefits from it, a short demonstration will be added after capture and review.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
