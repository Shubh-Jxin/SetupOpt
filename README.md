# SetupOpt

SetupOpt is a lap-time simulator and setup optimizer for an F1-style race car. Its first experiment asks a single question: **At Monza, does the time gained from running more wing through the corners outweigh the time lost on the straights?**

**Status:** Phase 0 — model specification and experiment design.

## First experiment: wing setting at Monza

The simulation will run the same vehicle around the same Monza racing line at several wing settings. Each setting selects a pair of aerodynamic properties: downforce and drag. Vehicle mass, wheel power, tyre grip, and circuit geometry stay fixed across runs.

For each setting, the simulator will calculate speed and elapsed time as functions of distance around the lap. The main comparison will be the cumulative time difference relative to a baseline setup. This makes it possible to see where a higher-wing car gains time, whether it keeps that advantage through the following straight, and which of the tested settings produces the shortest lap.

The initial aerodynamic map will use illustrative values. The experiment will also vary the assumed drag penalty to test how strongly the result depends on that choice.

## How the simulation works

The first version will use a fixed-path, quasi-steady-state model. The circuit is divided into short segments, and the solver uses the curvature of each segment to determine how fast the car can travel through it.

1. Calculate the cornering speed limit from curvature, tyre grip, and aerodynamic downforce.
2. Sweep forward around the circuit to determine how quickly the car can accelerate with the available wheel power and grip.
3. Sweep backward to determine where braking must begin for each upcoming corner.
4. Repeat the passes until the speed profile joins smoothly across the start/finish line, then integrate travel time over the lap.

Braking, acceleration, and cornering share the available tyre grip. Aerodynamic drag acts throughout the lap. The initial model assumes a flat, dry circuit, constant vehicle mass, and a fixed racing line. It represents a configurable F1-style vehicle with estimated parameters.

## First milestone

- [ ] Verify cornering speed on a constant-radius circle and braking distance on a straight.
- [ ] Load a Monza circuit path and inspect its curvature through the chicanes.
- [ ] Generate a full flying-lap speed profile and check that the result converges as segment length decreases.
- [ ] Sweep wing settings and plot lap time against wing setting.
- [ ] Compare two setups using a speed-colored circuit map, speed traces, and cumulative time difference.
- [ ] Compare the simulated profile with one historical Monza qualifying lap and document the largest discrepancies.

## Validation

The first test has a hand-calculated answer. On a 100 m radius circle with a tyre-friction coefficient of 1.2, no aerodynamic forces, and sufficient power, the expected steady cornering speed is **34.31 m/s** and the expected lap time is **18.31 s**.

For Monza, validation will include checking the tyre-force limits throughout the lap, moving the start/finish point to confirm that it does not change the result, and halving the segment length to measure numerical convergence. Historical telemetry will provide a separate check on the shape of the speed trace, particularly braking locations and minimum corner speeds.

## Planned stack

The simulation engine will use Python, NumPy, and SciPy. The first plots will use Matplotlib. A React and TypeScript dashboard will make setup comparisons interactive once the solver has passed its numerical checks.

A later version will expose the simulation through Cloudflare Workers and let an OpenCode engineering agent run controlled experiments. For example, the agent could run a wing sweep, compare the two fastest setups, and identify the section responsible for the difference. Its numerical conclusions will reference saved simulation results.

## Data and references

- [TUM racetrack database](https://github.com/TUMFTM/racetrack-database) — circuit geometry and calculated racing lines.
- [TUM lap-time simulation](https://github.com/TUMFTM/laptime-simulation) — reference implementation for quasi-steady-state lap simulation.
- [OpenF1](https://openf1.org/docs/) — historical lap timing and car telemetry.