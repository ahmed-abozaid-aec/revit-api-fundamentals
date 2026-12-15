# Hello Project

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A compact Revit command that turns the active project's identification data into a readable project-information report.

Individual ITI Revit API course task · Day 01, task 01.

## What It Does

- Displays the document title and project name, number, author, client, address, issue date and status.
- Makes missing metadata visible with a consistent not-set label.

## How It Works

1. Open a Revit project and invoke the command.
2. Read the project-information summary in the result dialog.

## Technical Highlights

- Revit document access
- Project metadata
- TaskDialog reporting

## Scope and Limitations

- Displays metadata without editing it or assessing completeness.
- Long dialog output may be shortened; no report file is generated.

**Model or data impact:** Reads project information; does not modify the model.

## Validation and Evidence

![Result dialog in Revit: project information of the Snowdon Towers sample model](evidence/screenshots/result.png)

Recorded in Revit 2024 on 12 December 2026, on the Autodesk Snowdon Towers sample model.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
