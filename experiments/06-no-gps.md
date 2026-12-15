# Experiment 06 — A Whole Route With No GPS

[← Previous](05-gps-reference.md) · [Back to the start](../README.md) · [Next →](07-return-home.md)

## The question

Can the drone fly a full 1 km route and land at the target **with no GPS at all**, from take-off to landing?

## Why it matters

This is the main goal: a drone that keeps working when GPS is blocked from the start.

## What we did

The only source of position was the camera and a map made before the flight from real drone video. Near point B, a printed marker on the ground guided the last part of the landing. We flew 8 flights on three random routes, at 40 m and at 80 m.

## Video

[![A full flight with no GPS. Green dots are accepted camera positions](https://img.youtube.com/vi/p7CIx3EDawY/maxresdefault.jpg)](https://youtu.be/p7CIx3EDawY)

*Click to watch (2:27). No GPS from take-off to landing. Green dots are accepted camera positions.*

## Graphs

| A good flight | The failed flight |
|---|---|
| ![A good flight with no GPS](../images/ex06_good_flight.png) | ![The failed flight, which landed 35 m away](../images/ex06_failed_flight.png) |
| Landed **0.19 m** from B. | Only 18 % of pictures gave a position. The drone slowly drifted off the line (black) while it *thought* it was on it (orange). It landed **35 m** from B. |

![Errors over time in the good flight](../images/ex06_good_flight_errors.png)

*The good flight over time. Green dots = camera positions (small errors). Orange = the autopilot's error. It rises in gaps with no camera position and falls again when matches return.*

## What we found

- **7 of 8** flights landed less than **0.2 m** from B, with no collisions.
- The accepted camera positions were accurate: typically **0.2 m to 0.9 m**.
- The one failure was not caused by **wrong** positions. It was caused by **too few** positions over a long stretch. The drone's estimate drifted, and the landing marker was out of view.
- A ninth flight was stopped before take-off by our safety check, because the landing spot was on a 12° slope. This was the correct decision.

## What it means

A drone can fly and land precisely with no GPS, using only its camera and a map. The risk is a long gap without matches. The answer is to plan routes over recognisable ground, and to stop a landing if the marker is not found.
