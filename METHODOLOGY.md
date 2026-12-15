# Methodology: How We Test

[← Back to the start](README.md)

This page explains **how** we develop and test the drone. The same approach works for many kinds of robots and vehicles.

---

## 1. Start with a clear question

We do not start with "build a drone". We start with one clear need:

> *The drone must finish its mission and come home, even when GPS is blocked or false.*

Every experiment then answers one smaller question that moves us toward this goal.

---

## 2. Simulate before you fly

Real flight tests are slow, expensive and risky. A crash can destroy months of work. So we test in a **simulation** first.

Our simulation has three parts:

| Part | What it does | In everyday terms |
|---|---|---|
| **A 3D copy of a real place** | We flew an ordinary camera drone over a real neighbourhood and turned the video into a detailed 3D world. | Like a very detailed video game level of a real town |
| **A physics engine** | It calculates how the drone moves: weight, lift, wind, motors, gravity. It also renders the pictures from the drone's cameras. | The "laws of nature" of the virtual world |
| **The real autopilot software** | The same open-source autopilot (ArduPilot) that flies many real drones flies our virtual drone. | The drone's "brain" is real, only its body and the world are virtual |

Because the autopilot is the real one, what works in the simulation is a strong first step toward what works in the air.

**A big advantage:** in the simulation, we always know exactly where the drone really is ("the truth"). So we can measure the error of every position guess, every second, in every flight.

---

## 3. Build up one step at a time

We test one new ability per experiment. Each one depends on the ones before it.

```
 01 Plan a safe path          ─┐
 02 Turn pictures into maps    ├─ Basic abilities
 03 Find yourself on a map    ─┘
 04 Fly safely in bad weather  ── Is the aircraft itself safe?
 05 Fly with GPS              ── The reference ("how good is normal?")
 06 Fly with no GPS at all    ─┐
 07 Lose GPS, fly home         ├─ The real goal, harder each time
 08 Lose GPS, plan a short way ─┘
```

If a later experiment fails, we can see which basic ability caused it.

---

## 4. How the drone finds itself without GPS

1. **Look down.** A camera under the drone takes about 10 pictures each second.
2. **Make a "map view".** Each picture is turned so north is up and scaled to real metres. The drone uses the height of buildings and trees for this (experiment 02).
3. **Compare with a map.** The drone slides the picture over its map and finds where it fits best (experiment 03). The map can come from an earlier flight, or the drone can draw it itself during the same flight (experiments 07 and 08).
4. **Check the answer.** A position is used only if the match is clear and agrees with where the drone expects to be. Bad matches are rejected.
5. **Tell the autopilot.** The accepted position goes to the autopilot as if it came from a GPS.
6. **Land precisely.** Near the landing point, a printed marker on the ground gives the final position.

Between good matches, the drone estimates its movement from its motion sensors. These estimates slowly drift, so regular matches are important.

---

## 5. How we measure success

| Measure | What it means | Good result |
|---|---|---|
| **Landing distance** | How far from the target point the drone touched down | Less than 1 m |
| **Collisions** | Did the drone hit anything? | Zero |
| **Position error** | Distance between where the drone *thinks* it is and where it *really* is | A few metres or less |
| **Match rate** | Share of camera pictures that gave a usable position | Higher is better |
| **Longest gap** | Longest time with no usable camera position | Shorter is better |
| **Pass rate** | Share of flights that met all the safety rules | As close to 100 % as possible |

We often report the **median** (the middle value) and the **95th percentile** (95 % of values are smaller than this). The second one shows the "bad moments", not only the typical case.

---

## 6. Test the bad cases on purpose

The real world is not calm and perfect. So we:

- fly **hundreds of flights with random weather**: wind, gusts, heat, cold, high mountains (experiment 04),
- **add random errors to the aircraft model**, because no computer model of an aircraft is perfect,
- **switch off the GPS at a bad moment**, far from home (experiments 07 and 08),
- **keep and study every failure**. Each one is in the results, with its cause when we know it.

---

## 7. Repeat and compare

Most experiments fly the same route several times, or compare two methods on the same route. One good flight can be luck. Several similar results are evidence.

---

## Next: [Results →](RESULTS.md)
