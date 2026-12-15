# Conclusion

[← Back to the start](README.md)

---

## What we set out to do

We wanted a surveillance drone that can finish its mission and come home **even when GPS is blocked or false**. Our idea was simple: let the drone look down, compare what it sees with a map, and work out where it is.

## What we showed

In a realistic simulation of a real neighbourhood, flown by real autopilot software:

- The drone **plans its own safe path** around buildings in seconds.
- It can **make an accurate map** from ordinary drone video, or draw one itself during the flight.
- It can **find its position on that map** to about 1 m, many times each second.
- It flew whole routes **with no GPS at all** and landed within 20 cm of the target in 7 of 8 flights.
- When the GPS stopped far from home, it **flew home on the map it had just made** in 6 of 6 flights.
- When the way back was long, it **planned a short way home** over recognisable ground, and landed in 9 of 9 flights. Retracing the route ran out of battery.
- The aircraft itself flew safely in **91.5 % of 400 random-weather flights**, and we know where the limits are.

## What we learned

1. **Test in simulation first, and measure against the truth.** We found and fixed many problems at no risk and low cost.
2. **Build one ability at a time.** When something failed, we could see which ability caused it.
3. **Failures are the most useful results.** The one route that missed its target showed us the real risk: not wrong positions, but long gaps with no position.
4. **Navigation and planning belong together.** Knowing *where* you can navigate is as important as navigating.
5. **Simple ideas can be powerful.** "Look down and compare with a map" is an old idea. Good engineering makes it reliable.

## Where this leaves us

The approach works in simulation. The weak spots are known, and there is a plan for each one (see [Improvements](IMPROVEMENTS.md)). The next step is to repeat the same experiments in the air: first on a smaller test aircraft, then on the full-size drone.

## An approach anyone can use

You can use the same approach for any robot or vehicle:

> **Define the need → simulate → test one ability at a time → measure against the truth → keep the failures → improve → repeat → then fly.**

---

*All results on these pages come from simulation. This project is in development. The design and the software are not public.*
