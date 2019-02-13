## Agenda

General:
* Update from [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
  * AI @ALL - review RFC in #861 "Local and body frames" for next meeting.
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call). A few choice items:
* [Pymavlink#237: message CRC checksum is wrong when a mavlink_message_t is converted to a sending buffer](https://github.com/ArduPilot/pymavlink/issues/237) - quick update.

HamishW
- [Smart battery messages](https://github.com/mavlink/mavlink/pull/1072) - additional faults, how does it live in context of BATTERY_STATUS?
- [RC RSSI prior art](https://github.com/mavlink/mavlink/issues/1027#issuecomment-460109479)
- Pymavlink [mavschema: Add default and restricted attributes to params #258](https://github.com/ArduPilot/pymavlink/pull/258)
- Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157)
- [Add new PWM output message - #926](https://github.com/mavlink/mavlink/pull/926)

CHECK Status
- @JamesP and @MichaelS (or Lorenz/Thomas) to engage with [Local and body frames](https://github.com/mavlink/mavlink/issues/861) and add comments. Discuss next week.
- @WickedShell [File format discussion](https://github.com/mavlink/mavlink/issues/989) - Attempt to re-engage in next two weeks.


## Notes 
### Call 1

- Discussion about adding a stalebot on issues. Some concerns, but agreed that it is something we can try and then review. see [1076](https://github.com/mavlink/mavlink/pull/1076)
- [Smart battery messages](https://github.com/mavlink/mavlink/pull/1072) 
  - Generally looking good. Add additional faults. Add clarification of when it is used (ie Battery>FC, FC>GCS). Clarify that it is used for smart batteries *instead of* BATTERY_STATUS. 
  - Then get it in. 
- [RC channels RSSI definition does not match prior art](https://github.com/mavlink/mavlink/issues/1027#issuecomment-460109479)
  - Agreed that changing range from `[0-100], 256=not used` to `[0-255], 256=not used` gives the greatest compatibility with existing systems, while still retaining the ability to declare something as not used.
  - Assumption is that real systems using old `0-256` range will never/rarely actually emit 256.
  - Probably the additional range of 0-256 over 0-100 is not in practical terms all that useful. Change is for compatibility reasons, not technical merit. 
  - JamesP agreed change will be made to match in ArduPilot.
  - HamishW Action to create PR and then remind all involved after it goes in. 
- Pymavlink [mavschema: Add default and restricted attributes to params #258](https://github.com/ArduPilot/pymavlink/pull/258) 
  - discussed how to get it moving
  - Tagged James, and he will push it. 
- [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157) doc - Lorenz agreed to review.
- [MOTOR_TEST service updates to common.xml](https://github.com/mavlink/mavlink/pull/1065) - needs architectural reword. Discuss with Daniel.
- [DISTANCE_SENSOR message: Fix covariance field](https://github.com/mavlink/mavlink/pull/1047) - needs to be fixed in compatible way. Decision to modify as [here](https://github.com/mavlink/mavlink/pull/1047/files#r254166233)
- [Radio link information and settings related messages](https://github.com/mavlink/mavlink/pull/1073)
  - Not sure if scales enough. Alternative to map to parameters.
  - See if they know about RADIO_STATUS
  - Do not need to get AP

- Discussed: Include RUST MAVLink libraries into MAVLink project
  - Suggestions, discuss with Dan Agar about any existing work being done.
  - Coordinate a call with proposers to find out their needs and plans - evaluate if this a path for support (including state of project, validation tools, etc.)


#### AI:

HamishW
- **DONE:** [Smart battery messages](https://github.com/mavlink/mavlink/pull/1072) - update as discussed and merge.
- IN PROG: PRS - [RADIO_STATUS](https://github.com/mavlink/mavlink/pull/1078) and [1083](https://github.com/mavlink/mavlink/pull/1083):  Create PR for [RC channels RSSI definition does not match prior art](https://github.com/mavlink/mavlink/issues/1027#issuecomment-460109479)
- [IN PROG](http://discuss.px4.io/t/migrade-rust-mavlink-repo-under-dronecode/9463/3): Coordinate meeting with Rust MAVLink team
- - IN PROG: [Add new PWM output message - #926](https://github.com/mavlink/mavlink/pull/926) - Push this along. 
- [MOTOR_TEST service updates to common.xml](https://github.com/mavlink/mavlink/pull/1065) - see if can discuss with Daniel
- **DONE:** [DISTANCE_SENSOR message: Fix covariance field](https://github.com/mavlink/mavlink/pull/1047) - modify as per [here](https://github.com/mavlink/mavlink/pull/1047/files#r254166233)
- **DONE:** [Radio link information and settings related messages](https://github.com/mavlink/mavlink/pull/1073) - Ask if they know about alternative messages. This is progressing.


## Attendees

HamishW, LorenzM, JamesP, JulianO