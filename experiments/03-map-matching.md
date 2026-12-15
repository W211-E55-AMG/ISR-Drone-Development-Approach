# Experiment 03 — Making a Map and Finding Yourself on It

[← Previous](02-seeing-in-3d.md) · [Back to the start](../README.md) · [Next →](04-weather.md)

## The question

1. Can we make an accurate map from ordinary drone video?
2. Can the drone find its own position on that map during a flight?

## Why it matters

GPS can be blocked. But the ground below the drone does not change, and the camera can see it in daylight. Also, a position from the map does not slowly drift, unlike a position from motion sensors alone.

## What we did

**Part 1 — the map.** We flew a normal camera drone at 80 m over the area. Each video frame was placed on the ground and added to one large map that grows as the drone flies. We then checked the map against an accurate 3D survey and against satellite pictures.

**Part 2 — finding itself.** In the simulator, the drone flew at 40 m **without GPS**. About 10 times each second, it looked for its camera picture on the map.

## Videos

[![A map that grows from real drone video](https://img.youtube.com/vi/uGFtnj2yh9w/maxresdefault.jpg)](https://youtu.be/uGFtnj2yh9w)

*Part 1 (4:54): a map built frame by frame from **real** drone video at 80 m, 4 × real time.*

[![The drone finds itself on the map in flight](https://img.youtube.com/vi/KwMwd4XY97g/maxresdefault.jpg)](https://youtu.be/KwMwd4XY97g)

*Part 2 (2:33): the drone flies with no GPS and finds itself on the map.*

## Graph

![Position errors during the flight](../images/ex03_fix_errors.png)

*Green dots: the error of each accepted camera position (most are below 1 m). Orange line: the error of the autopilot's position. It grows when the camera gives no position for a while, and falls again when good matches return.*

## What we found

| Item | Result |
|---|---|
| Map accuracy (against a 3D survey) | about **2 m** on average |
| Map accuracy (against satellite pictures) | **2.6 m** typical difference |
| Pictures that gave a usable position in flight | about **half** |
| Error of those positions | **0.66 m** typical, under **1.5 m** for 95 % of them |
| Landing | **2 cm** from the target |

The camera does **not** match over water, plain roofs or new construction. At 20 m, each picture shows too little ground, so we fly at 40 m or higher.

## What it means

A map made from normal drone video is good enough to navigate by. The drone does not get a position from every picture, but the positions it accepts are accurate. The challenge is the gaps between good matches.
