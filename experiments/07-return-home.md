# Experiment 07 — Losing GPS and Flying Home on Its Own Map

[← Previous](06-no-gps.md) · [Back to the start](../README.md) · [Next →](08-smart-return.md)

## The question

The drone starts with GPS. During the flight, it **draws its own map** from its camera. Far from home, the GPS suddenly stops. Can it fly home using only the map it just made?

## Why it matters

A map made before the flight is not always available, and it can be out of date. A map that the drone makes during the same flight is always current, and it covers exactly the ground it flew over. So the drone can always find its way back along its own path.

## What we did

- Take off at home (A) with GPS and fly toward B.
- Draw a map from the camera. The map is kept in memory only; nothing is saved.
- At **80 %** of the way, switch the GPS off.
- Turn around and fly home using only the new map. Land on a marker at home.

Two routes: a straight route at 80 m and a planned route at 40 m. Three flights each.

## Video

[![The drone loses GPS and flies home on its own map](https://img.youtube.com/vi/H-XX0iZ5jEU/maxresdefault.jpg)](https://youtu.be/H-XX0iZ5jEU)

*Click to watch (4:42). Watch the map grow, the GPS stop, and the drone return home.*

## Graphs

| The map in memory when GPS stopped | Errors over time |
|---|---|
| ![The map the drone made, at the moment the GPS stopped](../images/ex07_map_at_loss.png) | ![Position errors before and after the GPS loss](../images/ex07_errors.png) |
| The red line is the flight home after the GPS stopped (red star). It stays on the map the drone made. | The error stays small after the GPS stops. |

## What we found

- **6 of 6** flights landed back home, **0.19 m to 0.26 m** from the marker, with no collisions.
- On the straight route at 80 m, the drone's position error stayed under about **4 m** after GPS loss.
- On the 40 m route, the map strip is narrower. There were gaps of up to 17 seconds without a match, and the error grew to 32–46 m for a while. The drone found itself again before reaching home in every flight.
- The map needs little memory: under 1 MB for each 1000 m² of ground.

## What it means

A drone can make its own "breadcrumb" map and use it to come home when GPS fails. It works best at higher altitude, where each picture covers more ground. Flying back the same way, however, doubles the distance. Experiment 08 solves this.
