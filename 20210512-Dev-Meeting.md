## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [Add simple FSM support to ORBIT_EXECUTION_STATUS message in common.xml #1622](https://github.com/mavlink/mavlink/pull/1622) - happy with proposal?
  - I would like to add better value than NaN for default Position - this adds to COMMAND LONG/INT confusion. What is valid?

- [common: make PARACHUTE_ACTION enum consistent #1633](https://github.com/mavlink/mavlink/pull/1633) - OK to merge. Minor cleanup.

- Get things into flight stacks: 
  - [Geofence action command per-fence](https://github.com/mavlink/mavlink/pull/1482) - merged into development.xml. 
  - [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation. PX4? Good to have QGC in place at least.

Queries we didn't cover last time. 

- [common.xml: add fields to smart_battery_info](https://github.com/mavlink/mavlink/pull/1618) - Any objections? Any implementers?
- [MAVLink signature check in C library does not check signing_streams's link_id when creating new stream #1619](https://github.com/mavlink/mavlink/issues/1619) - can I get a technical review please?

## Notes



Attendees: ?HamishW, Lorenz, JulianO, Apologies: JamesP