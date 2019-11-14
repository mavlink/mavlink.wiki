## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).




## Notes 
### Call 1

Under construction

- **DONE** [#1264 More support for ICE monitoring](https://github.com/mavlink/mavlink/issues/1264)
  - JamesP provided links to info about messages and work done in ArduPilot on this topic.
  - AI HamishW to post into issue.

- [#1228 common.xml: add AIS message](https://github.com/mavlink/mavlink/issues/1228)
  - James reviewed and approved. This is waiting on a PR to support cdeg/s field type used by AIS.

- [#929 No way to transmit airspeed reference](https://github.com/mavlink/mavlink/issues/929)
  - James P thinks that the specific message is useful. But only low rate one.
  - AI HamishW to propose PR to un-stall this one. Following up with DanielA.

- **DONE** [#1234 Add messages for power regulation and temperature status reporting](https://github.com/mavlink/mavlink/issues/1234)
  - AI JamesP to review and comment. Ie get this moving again.

- [Microservices proposal](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit?usp=sharing).
  - Big discussion on whether this is too heavyweight. JamesP "why is this better than properly versioning mavlink - e.g. just publishing a git hash vs changed functionality.
  - Hamish because that lets you integrate with known systems but not unknown ones. James - should you really do that from a safety perspective. Hamish - Yes.
  - Julian - we have a number of cases where this makes lots of sense from management perspective.
  - James: Concerns about costs of tooling changes. HamishW Only tooling change is to add support in XSD to allow the XML to appear. Rest of stuff doesn't get built into library. This is all metadata.
  - JamesP; ArduPilot lives with this all the time. There are other solutions. 
  - HamishW: Late AI to add compare and contrast to doc.

Not Discussed:
- [Common Flight Modes Microservices](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
  - Action on Lorenz to do first evolution of spec/requirements.
- JulianOes discuss "MAVLink connection semantics
- [#1216 SET_POSITION_HOME: Add frame for local coordinates](https://github.com/mavlink/mavlink/issues/1216)


#### AI:

See above!

## Attendees

- HamishW, JulianOes, Jonas, JamesP


<!--
- [Routing with redundant links](https://groups.google.com/forum/#!msg/mavlink/7cZYSgguwNI/n4lkSWaQBQAJ) - HamishW wanted to understand what response meant.
- [#1171 Mission checksum package / Microservices protocol](https://github.com/mavlink/mavlink/issues/1171#issuecomment-510442177)
- [#1180 Deprecate MAV_CMD_REQUEST_* in favor of MAV_CMD_REQUEST_MESSAGE](https://github.com/mavlink/mavlink/pull/1180)
  - Ask Ollie if he wants to do PR.
- Gimbal messages - Gus and Julian had a fruitful discussion on the limitations of the current API proposal. Julian to integrate changes. 

List from 20190725
  - [#727 Extend EXTENDED_SYS_STATE message to include flight stage and safety switch status](https://github.com/mavlink/mavlink/issues/727)
  - [#880 add ESTIMATOR msgs, MAV_FIELD and MAV_SENSOR_TYPE enum](https://github.com/mavlink/mavlink/issues/880)
  - [#1182 Clarify use of multiple batteries](https://github.com/mavlink/mavlink/issues/1182)
  - [#1090 COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090)
  - [#1166 Add helper function for routing](https://github.com/mavlink/mavlink/issues/1166)
  - [#1147 Manual Control add 4 more joystick axes (channels 5-8)](https://github.com/mavlink/mavlink/issues/1147)
  - [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/issues/1146)
  - [#1130 Deprecate DO_MOUNT_CONTROL_QUAT](https://github.com/mavlink/mavlink/issues/1130)
-->

<!-- Actions to fully close out from previous weeks
- Add routing C++ code example: It is too hard for the average developer to figure out how to do routing without full parsing. Addresses #1092 and action item taken by Julian and Lorenz
- Manual control extensions: Need additional fields, but should stay well-defined (#1147)
- Charging station autopilot type (#1146): Preferred approach is to instead introduce a vehicle type "charging station" which then can be built out generically
- [Add Open Drone ID messages](https://github.com/ArduPilot/mavlink/pull/98) - Upstreaming these messages is considered welcome on the call.

- [#714 Add C++11 headers to c_library_v2](https://github.com/mavlink/mavlink/pull/714) - probably better to create a CPP library. AI @Lorenz to create this.
- [#1138 common: add ACCELERATION message](https://github.com/mavlink/mavlink/pull/1138) - @Lorenz propose LOCAL_POSITION_NED_COV as alternative.
- [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/pull/1146) - Needs more detailed discussion in dev call. [Invited them to attend](https://github.com/mavlink/mavlink/pull/1146#issuecomment-496816265)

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
-->