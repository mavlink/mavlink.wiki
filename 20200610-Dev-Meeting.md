## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).




## Notes 
### Call 1

- Hamish [Command: Clarify progress reporting](https://github.com/mavlink/mavlink-devguide/pull/243)
  - Cancel, update, continue.
  - Use same command to cancel by preference. No concurrency.
  - Note, affects [common: add MAV_CMD_DO_UPGRADE command #1382](https://github.com/mavlink/mavlink/pull/1382)

- Nicolas de Palezieux [COMPONENT_INFORMATION: add actual_compid field #1394](https://github.com/mavlink/mavlink/pull/1394) - How to get component metadata for non-MAVLink components.
  - Julian, where did you get with this?

- Julian - Using Component Information to query autopilot support
  - Don going to create PR.
  - Agree command/mission metadata can be same BUT split the definitions.
  - Json definitions to be in mavlink tree.

- Xtrack - propose remove the specific yaw/System yaw so only have centre>centre and tangent > centre. Other options make no sense for FW: (discussion here: [MAV_CMD_NAV_LOITER_TIME: add Heading Required field](https://github.com/mavlink/mavlink/pull/1383#issuecomment-637952305))
  - JamesP suggests Xtrack angle from loiter radius to track between centres. NaN means "system do whatever it wants".
  - AI Hamish to document. 

- Joe/Lorenz - MAVLink and NAT.
  - Basic discussion doc created (not ready for wider sharing). Looks like it can be iterated. Joe/Lorenz continuing to discuss and Joe working on implementation.
  - Addresses bigger space than Joe needs. 

- [Common Flight Modes](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit) 
  - Needs a real implementation and message definitions to progress.
  - This is important for compatibility, but we need to discuss priority (main drivers that kicked this off no longer exist).
  - Parked while we discuss/until someone picks it up.

- Not discussed:
  - [Deprecate all non MISSION_*_INT usage #1389](https://github.com/mavlink/mavlink/pull/1389) - FYI will be progressing this.

Attendees: HamishW, JulianO, Lorenz, JamesP, Jonas, BazookaJoe,