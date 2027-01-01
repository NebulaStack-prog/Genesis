# Genesis

> Orbit · Follow three disks through a deterministic collision experiment.

| Project Information | Details |
|---|---|
| Project ID | R2 |
| Direction | [Infotech](https://github.com/NebulaStack-prog/NebulaStack-Infotech) |
| Development Phase | Phase III |
| Version | 0.1.0 · Orbit |
| Platform | Linux x86-64 |
| Language | [Blood](https://github.com/anomalyco/blood) 0.0.30 |
| Status | Prototype |

## 📖 Overview

Genesis starts with a small simulation engine. Orbit runs without a graphical interface and exports the trajectory of each disk as CSV. Neuron and Evolution are planned.

## 💾 Installation and launch

Tested on Linux x86-64 with Blood 0.0.30 and Clang 19. Blood is pre-alpha, so use the tested compiler version. No third-party packages are required.

```sh
blood --version
blood check
blood test
blood run > trajectory.csv
```

For a standalone executable, run `blood build` then `./genesis` on Linux.

## 🧪 First experiment

Three disks move inside a 100 × 60 arena for 10 simulated seconds. The solver advances at 120 Hz and samples every half second. The CSV contains 21 snapshots × 3 disks, plus a header.

| Column | Meaning |
| --- | --- |
| tick | Elapsed physics steps. Divide by 120 for seconds. |
| id | Index in the initial scene, starting at zero |
| x, y | Center coordinates, measured from the lower left |
| vx, vy | Velocity in arena units per second |

Compare ticks 240 and 300. Disks 0 and 1 approach each other, exchange horizontal velocities and move apart. Try changing the third disk's initial velocity in [main.blood](main.blood) and compare the trajectories.

## 🛠 Orbit engine

[orbit.blood](orbit.blood) contains the solver. [tests.blood](tests.blood) exercises collisions, conservation laws, substeps and bounds.

- `step(mut bodies, arena, dt)` moves the disks at constant velocity, resolves wall contacts, then visits each unordered pair once in index order and clamps corrected positions.
- `collide(mut a, mut b)` splits penetration equally. For approaching disks it exchanges normal velocity components, preserving tangential velocity. Coincident centers use the positive x-axis as the contact normal.
- `advance(mut bodies, arena, seconds, slices)` divides an interval into equal steps. Use positive slices and choose a step small enough that the fastest disk travels less than the smallest radius per step.

Use finite values, positive radii, nonnegative time and an arena wider and taller than every diameter. All disks have unit mass. There is no gravity, drag or rotation.

**Limits.** Pair checks cost O(n²) per step. Discrete contacts can miss fast or grazing collisions. Walls discard overshoot and a single pass can leave residual overlaps in dense groups. Substeps reduce these errors. The solver is intended for small scenes.
