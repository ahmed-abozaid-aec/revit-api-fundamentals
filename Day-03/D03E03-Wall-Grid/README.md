# Wall Grid

**C# · Revit API**

[Back to the course index](../../README.md)

## Overview

A model-creation exercise that builds an orthogonal wall grid from fixed geometric rules.

Individual ITI Revit API course task · Day 03, task 03.

## What It Does

- Creates eight continuous walls forming a three-by-three cell arrangement.
- Uses 4 m spacing, 3 m unconnected height and the lowest existing level.
- Places the grid 220 m from the origin, away from existing model content.
- Sets the Marks `GRID_001` to `GRID_008` and the Comments `GRID` where the parameters are writable.

## How It Works

1. Run the command in a suitable project with a level and wall type.
2. The command creates the fixed grid in one transaction and reports the wall count.

## Technical Highlights

- Line geometry
- Metric inputs
- Element creation
- Transactions

## Scope and Limitations

- The cells are not Revit Room elements; no Rooms are created.
- Dimensions and location are fixed, and repeated normal runs create additional walls at the same location.

**Model or data impact:** Creates eight persistent model walls during a normal command run.

## Validation and Evidence

![3D view in Revit: the 8 new walls forming a 3 by 3 grid of 4 m cells](evidence/screenshots/3d-view.png)

![Result dialog in Revit: 8 walls created, 3 by 3 grid, 4.0 m each, marker GRID](evidence/screenshots/result.png)

Recorded in Revit 2024: the 3D view on 12 December 2026, and the result dialog on 17 December 2026 in the same setup. The dialog reports the marker `GRID`, which is the Comments value; the walls get the Marks `GRID_001` to `GRID_008`.

---

[Ahmed Abozaid](https://github.com/ahmed20abozaid24-sudo) · Project documentation and visual evidence only. Source code is not included.
