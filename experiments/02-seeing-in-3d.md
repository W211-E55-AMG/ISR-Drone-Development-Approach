# Experiment 02 — Seeing the Ground in 3D

[← Previous](01-path-planning.md) · [Back to the start](../README.md) · [Next →](03-map-matching.md)

## The question

Before the drone can compare a camera picture with its map, it must turn the picture into a "map view": north up, true size. What is the best way to do this?

## Why it matters

Imagine a photo taken straight down from a drone. The tops of tall buildings appear to **lean away** from the centre of the picture. If you treat the ground as flat, roofs appear in the wrong place, sometimes by 10 m or more. Then the picture does not fit the map.

## What we did

We compared two methods on the same flights:

| Method | How it works |
|---|---|
| **Flat** | Turn and scale the picture as if everything is on flat ground. Simple and fast. |
| **3D** | For each point in the picture, calculate where it really is, using a height map of buildings and trees. |

We measured how often each method lets the picture match the map at the correct place.

## Video

[![Flat method and 3D method side by side](https://img.youtube.com/vi/pWc9WULxM4Q/maxresdefault.jpg)](https://youtu.be/pWc9WULxM4Q)

*Click to watch (2:13). The camera picture, the flat result, the 3D result and the map, side by side.*

## Graph

![Camera pictures matched at the correct place, flat against 3D](../images/chart_flat_vs_3d.png)

## What we found

- The 3D method gave **more correct matches at every height**.
- The biggest gain was at **40 m**: 72 % of pictures matched, against 54 % with the flat method.
- In 5 out of 5 repeated flights, the 3D method gave more usable positions.
- At 20 m, each picture covers too little ground. There, the method is not the problem; the height is.

## What it means

Seeing the world in 3D matters for a low-flying drone. The 3D method is now the standard. The cost: the drone needs a height map of the area before it flies.
