# Results

[← Back to the start](README.md)

All results come from flights in the simulator (see [Methodology](METHODOLOGY.md)). Each experiment page has the videos and more graphs.

---

## Summary

| # | Experiment | Main result | Verdict |
|---|---|---|---|
| 01 | [Planning a safe path](experiments/01-path-planning.md) | Path ready in about 2.5 s. Followed to within about 1 m. No collisions | ✅ Works |
| 02 | [Seeing the ground in 3D](experiments/02-seeing-in-3d.md) | At 40 m, 72 % of pictures matched with the 3D method, 54 % with the flat method | ✅ 3D method adopted |
| 03 | [Making a map and finding yourself](experiments/03-map-matching.md) | Map accurate to about 2–3 m. Camera positions typically 0.66 m from the truth | ✅ Works, with gaps |
| 04 | [Bad weather](experiments/04-weather.md) | 366 of 400 random-weather flights passed (91.5 %) | ⚠️ Weak in strong mountain wind |
| 05 | [GPS reference](experiments/05-gps-reference.md) | 9 of 9 landed within 0.2 m | ✅ Reference set |
| 06 | [Whole route, no GPS](experiments/06-no-gps.md) | 7 of 8 landed within 0.2 m. 1 landed 35 m away | ⚠️ Long gaps are the risk |
| 07 | [GPS lost, fly home on own map](experiments/07-return-home.md) | 6 of 6 landed home, within 0.26 m | ✅ Works; best at higher altitude |
| 08 | [GPS lost, plan a short way home](experiments/08-smart-return.md) | 9 of 9 planned returns landed home, within 0.16 m. Going back the long way ran out of battery | ✅ Works |

---

## Key graphs

![Simulated flights that landed on target](images/chart_flights_on_target.png)

![Camera pictures matched at the correct place, flat against 3D](images/chart_flat_vs_3d.png)

![Pass rate in random weather](images/chart_weather_pass_rate.png)

![Distance home after the GPS was lost](images/chart_return_distance.png)

---

## Five things the results tell us

1. **The camera positions are accurate.** When the drone accepts a match, it is usually within 1–2 m of the truth.
2. **Gaps are the real danger, not wrong answers.** Every large error came from a long stretch with no usable match, over water, plain roofs or ground that looked different from the map.
3. **Height helps.** At 40 m and above, each picture covers enough ground to match well. At 20 m it does not.
4. **The landing marker makes landings precise.** Every successful flight landed within 0.3 m of the target.
5. **Planning matters as much as navigating.** A short, well-chosen way home was the difference between landing safely and running out of battery.

---

## Next: [Improvements →](IMPROVEMENTS.md)
