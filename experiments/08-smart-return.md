# Experiment 08 — Planning a Short Way Home

[← Previous](07-return-home.md) · [Back to the start](../README.md) · [Results →](../RESULTS.md)

## The question

After the GPS stops, can the drone **plan a short way home** over ground it can recognise, instead of retracing its whole route?

## Why it matters

On a long route, flying back the same way can double the distance after the GPS stops. The battery may not last. A smart return goes the short way, but only over ground where the camera can still find the drone's position.

## What we did

The drone flew a 2.6 km zig-zag route at 50 m. At 80 % of the route, just before the GPS stopped, it planned a way home and loaded it into its autopilot. We tested three kinds of map:

| Map used for the way home | What it means |
|---|---|
| **Own map** | Only the map the drone drew during this flight. The way home must stay over ground it already flew over. |
| **Earlier map** | A map made before the flight. It covers the whole area, so the drone can cut across. |
| **Both maps** | The two together. |

As a baseline, one more flight went back the same way it came (as in experiment 07).

## Videos

[![Planned return using its own map](https://img.youtube.com/vi/OHKPp-ZI-Rw/maxresdefault.jpg)](https://youtu.be/OHKPp-ZI-Rw)

*Own map (6:52). The planned way home is shown in magenta.*

[![Planned return using an earlier map](https://img.youtube.com/vi/1k_NIklGtG4/maxresdefault.jpg)](https://youtu.be/1k_NIklGtG4)

*Earlier map (6:27).*

[![Planned return using both maps](https://img.youtube.com/vi/lv8dPtw7RJg/maxresdefault.jpg)](https://youtu.be/lv8dPtw7RJg)

*Both maps (6:25).*

## Graphs

![Distance home after the GPS was lost](../images/chart_return_distance.png)

| The plan with its own map | The baseline: back the same way |
|---|---|
| ![The planned way home over the drone's own map](../images/ex08_return_plan.png) | ![The baseline flight, which ran out of battery](../images/ex08_baseline_flight.png) |
| Green = ground the camera can recognise. The magenta line is the planned way home: it uses the place where the route crosses itself as a shortcut. | The drone retraced the whole route and ran out of battery before home. |

![Planned way home using the earlier map](../images/ex08_prior_map_flight.png)

*With the earlier map, the drone cut almost straight across to home.*

## What we found

- **9 of 9** planned returns landed home, **6 to 16 cm** from the marker, with no collisions.
- Planning took **less than a third of a second**.
- The baseline flight (back the same way) **ran out of battery** and fell 310 m short of home.
- With the **earlier map**, the way home was shortest and fastest (about 820 m). But over ground the drone had not seen, the earlier map did not always look like what the camera saw. The drone went up to a minute without a match, and its error grew to about 12 m before it recovered.
- With its **own map**, the way home was longer (979 m) but the camera matched more steadily.

## What it means

A drone that plans its way home can survive a GPS loss that would otherwise end the mission. An earlier map gives the shortest way home. The drone's own map gives the most reliable positions. The next step is to let the planner learn how much to trust each map.
