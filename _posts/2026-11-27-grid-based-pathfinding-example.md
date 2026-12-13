---
layout: article
title: "A Guide to Grid-Based Pathfinding in Godot"
description: "Godot’s AStarGrid2D node makes grid-based pathfinding easy, whether you’re making a retro remake or a modern title."
date: 2026-11-27
category: "GODOT • PROGRAMMING"
image: /assets/images/godot-grid-pathfinding.svg
toc:
  - title: "Introduction to pathfinding"
    id: introduction
  - title: "Setting up AStarGrid2D"
    id: setup
  - title: "Updating the target cell"
    id: target-cell
  - title: "The final result"
    id: final-result
---

## Introduction to pathfinding {#introduction}

Pathfinding is the process of finding a route between two points while avoiding obstacles. In games, it is commonly used for character movement, enemy navigation, and strategy-game units.

One widely used approach is A* (A-Star). It searches for a low-cost route by considering both the distance already travelled and an estimate of the remaining distance.

## Setting up AStarGrid2D {#setup}

Godot includes the `AStarGrid2D` class, which is designed for pathfinding on a regular grid. Start by creating an instance and configuring its region and cell size to match your map.

```gdscript
var astar := AStarGrid2D.new()

astar.region = Rect2i(0, 0, 20, 12)
astar.cell_size = Vector2(32, 32)
astar.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_NEVER
astar.update()
```

After setting up the grid, mark any blocked cells as solid. The coordinates must correspond to cells in your tile map.

```gdscript
astar.set_point_solid(Vector2i(5, 4), true)
```

## Updating the target cell {#target-cell}

When the destination changes, request a new path using the start and target cell coordinates.

```gdscript
var path: Array[Vector2i] = astar.get_id_path(
    Vector2i(1, 1),
    Vector2i(15, 8)
)
```

You can then convert the returned cell coordinates into world positions for your character or navigation system. Make sure the start and destination are inside the configured region and are not blocked.

## The final result {#final-result}

With the grid configured and obstacles marked, `AStarGrid2D` can calculate a route across the map. The illustration below shows a sample route from a starting cell to a destination.

![A highlighted route across a grid]({{ '/assets/images/godot-grid-pathfinding.svg' | relative_url }})

This is a starter example. Adapt the grid dimensions, cell size, obstacle data, and movement logic to fit your own project.
