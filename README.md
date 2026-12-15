# Building a Drone That Can Find Its Way Without GPS

**An example approach to developing an ISR drone, explained for everyone**

This repository tells the story of how we develop a surveillance drone. It explains **what we tested, how we tested it, what we found, and what we will improve next**. It has videos and graphs, but **no code**. You do not need to be an engineer to read it.

[![Watch: the drone flies home after its GPS stops, using only its camera and a map it made during the flight](https://img.youtube.com/vi/H-XX0iZ5jEU/maxresdefault.jpg)](https://youtu.be/H-XX0iZ5jEU)

*Click the picture to watch the drone lose its GPS and fly home using only its camera (4:42).*

---

## The problem in one minute

An **ISR drone** (Intelligence, Surveillance and Reconnaissance) flies over an area and watches it with cameras. Our drone takes off and lands like a helicopter. It flies long distances like an aeroplane.

Almost every drone uses **GPS** to know where it is. But GPS signals are weak and can be:

- **jammed**: blocked by a stronger radio signal, so the drone has no position, or
- **spoofed**: replaced by a false signal, so the drone thinks it is somewhere else.

Without a good position, a drone can get lost, crash or fly to the wrong place.

**Our idea:** do what a person does when there is no phone signal. Look down, compare what you see with a map, and find your position. The drone has a camera that points straight down. It compares each picture with a map of the ground. We call this **map matching**.

---

## Our approach in five steps

1. **Simulate first.** We built a realistic 3D copy of a real neighbourhood from ordinary drone video. The drone flies there in a computer simulation. This lets us test hundreds of flights safely and cheaply. → [Methodology](METHODOLOGY.md)
2. **Test one ability at a time.** Each experiment answers one question, from easy to hard.
3. **Measure everything against the truth.** In a simulation, we always know exactly where the drone really is. So we can measure every error.
4. **Record the failures.** A failed flight teaches more than a good one. We show them too.
5. **Improve and repeat.** Each result tells us what to fix next. → [Improvements](IMPROVEMENTS.md)

---

## The eight experiments

Each experiment builds on the one before it.

| # | Question | Answer in short | Page |
|---|---|---|---|
| 01 | Can the drone plan a safe path around buildings? | Yes. A path is ready in about 2.5 seconds. The drone followed it to within about 1 m | [Path planning](experiments/01-path-planning.md) |
| 02 | What is the best way to turn a camera picture into a "map view"? | Using the height of buildings and trees helps. At 40 m, 72 % of pictures matched, against 54 % when the ground is treated as flat | [Seeing in 3D](experiments/02-seeing-in-3d.md) |
| 03 | Can the drone make a map, and find itself on it? | Yes. The map is accurate to about 2–3 m. In flight, the camera position is usually within 1.5 m | [Map matching](experiments/03-map-matching.md) |
| 04 | Does the drone fly safely in bad weather? | 91.5 % of 400 random-weather flights passed. Strong wind is the weak point | [Weather](experiments/04-weather.md) |
| 05 | How well does it fly with normal GPS? | 9 of 9 flights landed within 0.2 m of the target. This is our reference | [GPS reference](experiments/05-gps-reference.md) |
| 06 | Can it fly a whole route with **no GPS at all**? | 7 of 8 flights landed within 0.2 m. One missed by 35 m | [No GPS](experiments/06-no-gps.md) |
| 07 | If GPS stops mid-flight, can it get home on a map it made itself? | 6 of 6 flights landed back home | [Return home](experiments/07-return-home.md) |
| 08 | Can it plan a **short** way home after GPS stops? | 9 of 9 planned returns landed home. Going back the long way ran out of battery | [Smart return](experiments/08-smart-return.md) |

![Simulated flights that landed on target](images/chart_flights_on_target.png)

---

## Read more

| Page | What it covers |
|---|---|
| [Methodology](METHODOLOGY.md) | How we test: the simulator, the experiments, how we measure success |
| [Results](RESULTS.md) | All the main results on one page |
| [Improvements](IMPROVEMENTS.md) | What did not work well, and what we will do about it |
| [Conclusion](CONCLUSION.md) | What we learned, and what it means |
| [Glossary](GLOSSARY.md) | Simple explanations of the technical words |

---

## Important notes

- **All results are from simulation.** They show that the approach works in a realistic virtual world. Real flight tests come next (see [Improvements](IMPROVEMENTS.md)).
- **This is a product in development.** This repository shares the approach and the results only. The design, the software and the parts list are not public.
- The videos are sped up. Each one shows the drone, the view from its down-facing camera, the map and a live readout.
