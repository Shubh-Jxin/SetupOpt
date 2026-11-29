# Vehicle model

## First experiment

Compare wing settings on one fixed racing line at Monza. Each wing setting
selects a pair of downforce and drag values. Vehicle mass, wheel power,
tyre grip, and track geometry stay fixed across runs.

## Assumptions and units

- The car is modeled as a point mass on a flat, dry circuit.
- All calculations use SI units: metres, seconds, kilograms, and newtons.
- Track curvature is measured in 1/m. Its magnitude is 1/R for a turn
  of radius R and zero for a straight.
- Downforce is positive toward the road. It increases the normal load
  on the tyres. Drag acts opposite the direction of travel.
- Power means power delivered at the wheels, measured in watts.
- Braking, acceleration, and cornering share the available tyre grip.
- The simulation represents a flying lap. The car crosses the start
  and finish line at the same speed.

## First verification case

Use a circular track of radius R = 100 m, tyre friction coefficient
μ = 1.2, and gravitational acceleration g = 9.81 m/s². Disable drag
and downforce and assume sufficient wheel power.

At the cornering limit, the required centripetal force equals the
available tyre force:

    m v² / R = μ m g

The expected speed and lap time are:

    v = √(μ g R) ≈ 34.31 m/s
    t = 2πR / v ≈ 18.31 s

These are the reference values for the first solver test.