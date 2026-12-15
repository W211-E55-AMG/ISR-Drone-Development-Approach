# Experiment 04 — Flying Safely in Bad Weather

[← Previous](03-map-matching.md) · [Back to the start](../README.md) · [Next →](05-gps-reference.md)

## The question

Can the drone fly its full mission safely in wind, gusts, heat, cold and at high altitude, even if our computer model of the aircraft is not perfect?

## Why it matters

A surveillance drone must fly in the real weather of its area, not only on calm days. Also, every computer model of an aircraft has some error. The flight control must stay safe across the whole range of possible errors, not only for the "best guess" values.

## What we did

**Test 1 — calm against windy.** The same full mission twice: take off like a helicopter, change to aeroplane flight, cruise, change back, and land. Once in calm air, once in an 8 m/s (29 km/h) side wind.

**Test 2 — 400 random flights** (a "Monte Carlo" test). Each flight had random weather and random errors in the aircraft model:

| Weather set | Place | Temperature | Wind |
|---|---|---|---|
| Warm coastal | sea level | 18 °C to 34 °C | up to 10 m/s, gusts up to 5 m/s |
| Cold mountain | 1800 m to 3600 m | −20 °C to +2 °C | up to 12 m/s, gusts up to 8 m/s |

**Test 3 — fix and re-test.** We changed some flight settings to give the wing more safety margin, then flew the 100 hardest cases again.

## Video

[![Calm air on the left, 8 m/s side wind on the right](https://img.youtube.com/vi/4b9koWme4BQ/maxresdefault.jpg)](https://youtu.be/4b9koWme4BQ)

*Click to watch (5:48). The same mission in calm air (left) and in a side wind (right).*

## Graphs

![Calm air against side wind: height, speed, roll and pitch](../images/ex04_calm_vs_wind.png)

*Grey = calm air, red = side wind. From top: height, airspeed, roll (tilt left/right) and pitch (nose up/down). The two flights are almost the same. Note the fast wobble in roll near the end of the windy flight, during the slow vertical descent. It is not yet explained.*

| | |
|---|---|
| ![Pass rate in random weather](../images/chart_weather_pass_rate.png) | ![Hardest flights before and after the change](../images/chart_tuning_effect.png) |

## What we found

- Calm and windy flights both passed. Both landed less than **10 cm** from the pad.
- **366 of 400** random-weather flights passed (**91.5 %**).
- Most failures happened in **strong wind (9–12 m/s)** with a pessimistic wing model. The wing stalled (lost lift) in a turn or a gust.
- Hovering above **3000 m** pushes the lift motors to their limit, because the air is thin.
- After the change, **85 of the 100 hardest** cases passed, against 66 before. The cost is about 5 % more energy.

## What it means

The flight control is safe in most realistic weather. The weak points are now known: strong mountain wind and very high altitude. We know where to improve before real flights.
