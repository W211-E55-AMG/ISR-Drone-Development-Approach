# Experiment 01 — Planning a Safe Path

[← Back to the start](../README.md) · [Next experiment →](02-seeing-in-3d.md)

## The question

Can the drone plan its own safe path from A to B, around buildings and trees, when it flies low?

## Why it matters

At low height, a straight line from A to B goes through houses and trees. The drone needs a path around them, with a safety gap. Later, when there is no GPS, the path should also stay over ground that the camera can recognise. Water and plain roofs all look the same, so the camera cannot find its position there.

## What we did

The drone uses a height map of the area. A path planner searches for the shortest path that keeps a safety gap from everything that is too tall. A second version (the "map-aware" path) also avoids ground that is hard to recognise. The drone then flew the path at 20 m in the simulator.

## Video

[![The drone flies a planned path around buildings at 20 m](https://img.youtube.com/vi/dSuo4XGGTyw/maxresdefault.jpg)](https://youtu.be/dSuo4XGGTyw)

*Click to watch (3:47). The drone flies the planned path at 20 m with GPS.*

## Graphs

| The plan | The flight |
|---|---|
| ![Planned path over the height map](../images/ex01_route_plan.png) | ![Planned path, real track and the autopilot's estimate](../images/ex01_flown_track.png) |
| **Red** = too tall to fly over, **orange** = safety gap, **blue** = poor ground for the camera (water). The dashed white line is the straight line from A to B; the blue line is the planned path. | The planned path, where the drone really flew, and where the autopilot thought it was. The three lines are almost on top of each other. |

## What we found

- The planner made a 1.3 km path in about **2.5 seconds**.
- The drone stayed within about **1 m** of the path (95 % of the time) and hit **nothing**.
- It landed **0.83 m** from point B.
- At 40 m, most buildings are below the drone. Then the "map-aware" path is usually the same as the normal path. Where it was different, it gave more camera positions. One case is not enough to be sure.

## What it means

The drone can plan and fly its own safe low-level path in seconds. The idea of "keep the drone over recognisable ground" is promising, but it needs more tests and a better way to predict which ground works well.
