# ArduPilot Waypoint Simulations

Collection of my ArduPilot waypoint simulations.

## Mission 1: ArduCopter waypoint flight

Autonomous takeoff, three waypoints and return-to-launch, flown in ArduPilot software-in-the-loop (ArduCopter 4.8.0-dev) with Mission Planner.

![Planned vs. flown](planned_vs_flown.png)

| Metric | Result |
|---|---|
| Route length | 1.14 km |
| Altitude | 30.5 m |
| RMS cross-track error | 0.21 m |
| Max cross-track error | 1.4 m (at a waypoint turn) |

The flown path is the EKF position estimate from the DataFlash log. Cross-track error is the distance to the active route segment, from the first waypoint leg through the return leg.

### Files
- `demo_mission.waypoints`: the mission

### Next
- Add wind and compare tracking error
- Change controller gains and compare the response
