# Improvements: What We Will Do Next

[← Back to the start](README.md)

Good testing does not only show what works. It shows exactly what to improve. This page lists what we learned from the weak spots, and our plan for each one.

---

## 1. Fewer gaps between camera matches

**What we saw:** every large position error came from a long time with no usable match (experiments 06, 07 and 08). The drone then relies on its motion sensors, which slowly drift.

**What we will do:**
- Teach the path planner which ground matches well, **from real match results**, not only from how "busy" the ground looks.
- Set a limit on how far the drone may fly without a good match.
- Treat flight height as a planning choice: fly the way home a little higher, so each picture covers more ground.
- Adjust the "is this match trustworthy?" check, so it accepts more good matches on narrow maps.

## 2. Know how much to trust each map

**What we saw:** a map made before the flight gave the shortest way home. But in some places it did not look like what the camera saw, so matches failed for up to a minute (experiment 08).

**What we will do:** compare the earlier map with the live camera while the drone flies out. Then the planner knows which parts of the earlier map it can trust, and prefers ground that the drone has already seen when the detour is short.

## 3. Get the timing exactly right

**What we saw:** there is a small delay (about a quarter of a second) between when a picture is taken and the position that is stored with it. At hover speed this is about 1 m. At aeroplane speed it is about 6 m.

**What we will do:** use the exact moment each picture is captured.

## 4. More safety checks

- **Do not land if the landing marker is not found.** In the one failed flight, the drone landed 35 m away because it believed it was at the target.
- **Include the battery in the return plan.** In our tests the battery was enough, but the planner does not check it yet.

## 5. Stronger in bad weather

**What we saw:** strong mountain wind (9–12 m/s) and hovering above 3000 m were the weak points. A small, fast wobble appeared during one windy descent.

**What we will do:** improve the wing's safety margin in turns and gusts, check the lift power for high altitude, and study the wobble.

## 6. A return in aeroplane mode

Today the drone turns around and flies home in helicopter mode. An aeroplane cannot turn on the spot, so its turn may leave the mapped ground. We will add a return that circles over known ground first.

## 7. Make the test world harder

In the simulator, the light and the scene do not change between the flight out and the flight back. Real light, shadows and seasons do. We will test with changed lighting and scenery.

## 8. From simulation to real flights

The simulation results are strong, but they must be confirmed in the air. Our plan is careful and step by step:

1. **A smaller, low-cost test aircraft first.** It runs the same navigation software, so we can test in the real world with less risk and cost.
2. **Keep the camera pointing straight down.** The simulation assumed a camera that always looks straight down. A real aircraft tilts in turns. A motorised stabiliser keeps the camera level, so the real tests match the simulated ones.
3. **Measure against a very accurate reference.** In the air, there is no "perfect truth" as in the simulator. We will use a high-precision GPS (accurate to centimetres), on board only for measurement, to check the camera positions.
4. **Fly the same experiments again**, in the same order, from easy to hard.

## 9. Open questions we still have

We list these openly, because unexplained results are important too:

- Why did the 3D method give a slightly larger overall error in 2 of 5 repeated flights, although it gave more matches?
- Why did the autopilot's position seem about 6 m behind the truth during fast cruise, even with GPS? We think it is the timing delay in point 3, but this is not confirmed.

---

## Next: [Conclusion →](CONCLUSION.md)
