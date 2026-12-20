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

In video games, whenever there is a hero, there is usually always an enemy in some way, shape, or form. 
These enemies exist in order to bring a sense of challenge by threatening danger to the player. However, in order to bring that danger, they need to be dangerous - and this only comes through intelligence. They need to be smart enough so that they can move towards the player while also avoiding obstacles. This process is called pathfinding.
Pathfinding involves around finding an optimal path towards the target - which, in this case, is the player. There are many varieties of algorithms that can find these paths:

***-Depth First Search (DFS)*** - An algorithm where each possible path that the enemy can take is explored. Uses little computing power, but is very slow as each path is explored, including the long and useless ones. 

***-Breadth First Search (BFS)*** - An algorithm where every possible path that the enemy can take is explored at once using layers. Faster than DFS, but takes a lot more computational power.

***-Greedy Best-First Search*** - An algorithm that uses heuristics to have a goal-based search for the target. Very fast and efficient, but gets sidetracked by obstacles easily. 


***-Heuristics*** - an educated guess for the target of the search rather than an exact, blind calculation. Much faster and efficient than an exact calculation. 
  
***-Dijkstra's algorithm*** - An algorithm that uses distance calculations in order to find the most efficient path possible. However, fails at certain edge cases and does not use heuristics, so it searches blindly. 

I'm going to be discussing the A* (pronounced A-star) algorithm, which combines the principles of Dijikstra's algorithm and the heuristics in Greedy-Best-First-Search for maximum efficiency and accuracy in grid-based environments.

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
