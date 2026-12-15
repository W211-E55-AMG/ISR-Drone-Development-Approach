# Experiment 05 — The Reference: Flying with GPS

[← Previous](04-weather.md) · [Back to the start](../README.md) · [Next →](06-no-gps.md)

## The question

How well does the drone fly from A to B with normal GPS?

## Why it matters

This is the **reference**. Later, when we fly without GPS, we compare the results with these flights. Then any difference comes from the navigation, not from the aircraft.

## What we did

Three random A-to-B trips, each flown three ways:

- at **20 m** in helicopter mode on a planned path,
- at **40 m** in helicopter mode on a planned path,
- at **80 m** in aeroplane mode on a straight line.

During every flight, the camera system also ran **silently in the background**. It calculated positions, but the drone did not use them. This gave us free test data with no risk.

## Video

[![A straight GPS flight at 80 m](https://img.youtube.com/vi/n_dzr9WZklQ/maxresdefault.jpg)](https://youtu.be/n_dzr9WZklQ)

*Click to watch (1:35). A straight flight at 80 m in aeroplane mode.*

## Graph

![GPS route: plan, real track and autopilot estimate](../images/ex05_gps_route.png)

*The planned line, the real track and the autopilot's estimate are on top of each other.*

## What we found

- **9 of 9** flights landed less than **0.2 m** from B, with no collisions.
- The landing accuracy was the same at all heights and in both flight modes.
- In the background test, the camera gave a usable position for **24 % to 57 %** of the pictures.

## What it means

The aircraft, the missions and the landings work. Any problem in the next experiments must come from the navigation without GPS.
