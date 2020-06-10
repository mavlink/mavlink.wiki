## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- Hamish [Command: Clarify progress reporting](https://github.com/mavlink/mavlink-devguide/pull/243)
  - Cancel, update, continue.
  - Use same command to cancel by preference. No concurrency.
  - Note, affects [common: add MAV_CMD_DO_UPGRADE command #1382](https://github.com/mavlink/mavlink/pull/1382)

- Nicolas de Palezieux [COMPONENT_INFORMATION: add actual_compid field #1394](https://github.com/mavlink/mavlink/pull/1394) - How to get component metadata for non-MAVLink components.
  - Julian, where did you get with this?

- Julian - Using Component Information to query autopilot support
  - Where did you get with this.

- Xtrack - propose remove the specific yaw/System yaw so only have centre>centre and tangent > centre. Other options make no sense for FW: (discussion here: [MAV_CMD_NAV_LOITER_TIME: add Heading Required field](https://github.com/mavlink/mavlink/pull/1383#issuecomment-637952305))
  - If not, what do these options mean?
  - Note, am aware that we still want imagery in the guide on this. Action on me when I feel discussion is finished.

- Joe/Lorenz - MAVLink and NAT. Where was this published?

- [Deprecate all non MISSION_*_INT usage #1389](https://github.com/mavlink/mavlink/pull/1389) - FYI will be progressing this.

- [Common Flight Modes](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit) - let's do this


## Notes 
### Call 1





Attendees: ? HamishW, JulianO, Lorenz, JamesP, SilvanF, Matej, Jonas, BazookaJoe, Nicolas de Palezieux