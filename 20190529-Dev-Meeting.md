## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). 

  - [Clarify RFC process vs PRs](https://github.com/mavlink/mavlink-devguide/issues/185)
  - [#1147 Manual Control add 4 more joystick axes (channels 5-8)](https://github.com/mavlink/mavlink/pull/1147)
 opened 3 hours ago by m1kelyons 
  - [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/pull/1146)
  - [#1141 The latest released version is now six years old Dev Call](https://github.com/mavlink/mavlink/pull/1141)
  - [#1138 common: add ACCELERATION message](https://github.com/mavlink/mavlink/pull/1138)


Flight modes?

* Status updates
  * Discussion/progress major proposal: [Events Interface]
  - @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.
  * Upload mission - discuss with GCS vendors what they see as best way to handle lost Drone originating messages
  - JulianO: Report back on possible System ID allocation approaches and GCS discovery mechanisms/publishing heartbeat when not connected.
  * Lorenz/Hamish - What is happening with Rust team (Michal)
  - MichaelDb: PR to update `STATUSTEXT_LONG` with fields to allow longer messages. 
  - Minimal or fully specified XML? Direction of defaults? https://github.com/mavlink/mavlink/pull/1100
  - Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157) - I need to update further.
  - [COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090) - MatthiasG
  - [SET/GET message interval clarifications](https://github.com/mavlink/mavlink-devguide/issues/173) - persistence, what stream?
  - Ways to resolve conflicts in requests from multiple sources - GCS, Developer APIs, etc. Both different telemetry rates and safety critical systems. 



## Notes 
### Call 1
Discussed the following issues

- [#926 Add new PWM output message](https://github.com/mavlink/mavlink/pull/926) - Looks fine. Just push in. Done by Hamish in [#1148 Add Actuator output message](https://github.com/mavlink/mavlink/pull/1148)
- [#1142 OBSTACLE_DISTANCE: add higher angle resolution and angle offset](https://github.com/mavlink/mavlink/pull/1142) - Merge - looks sensible.

#### AI:

See above!

## Attendees

? HamishW, JamesP, JonasV, JulianO, OlliW, Lorenz, Stone