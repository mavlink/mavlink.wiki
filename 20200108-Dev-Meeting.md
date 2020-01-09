## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Notes 
### Call 1

- [Proposal: Deprecate all non MISSION_*_INT usage with a breaking change #1285](https://github.com/mavlink/mavlink/issues/1285)
  - JamesP not sure of the value. Hamish to re-read and comment. 

- HamishW: RSSI defn
  - `rssi` fields are in *device-dependent units/scale* which makes hard for GSC to present.
  - For GCS to usefully display needs to either be predictable, or message needs to provide the scale used. Former puts burden on sender to parse into desired format. Latter, buts burden on GCS to do conversions.
  - Dev team not sure that we can improve this without more expertise.
  - Requested Don act as [stakeholder](https://github.com/mavlink/qgroundcontrol/issues/7917#issuecomment-572322838).

- [MAVLinkFTP: Require support of compressed (text) files #1275](https://github.com/mavlink/mavlink/issues/1275)
  - Julian suggested can use .gz format for compressed files.
  - HamishW prompted for next steps, which should probably be prototype in QGC.
  
- Gimbal interface progress discussions
  - Has been submitted to Gremsy for discussion.
  - JamesP: Don't deprecate old messages (worried about old messages being deleted early). HamishW suggested what we actually need is not deprecate tag but superseded or obsolete - essentially a tag to indicate the upgrade path without indicating imminent removal. 
  - JulianO hopes to merge new messages as WIP in coming weeks. Will also do initial protocol docs.

- [#1264 More support for ICE monitoring](https://github.com/mavlink/mavlink/issues/1264)
  - HamishW raised that this is ardupilot message set that may be needed for common.
  - Result is that this issue has been closed for now. The messages are being iterated in ArduPilot. If there is interest in having them in common again we will discuss with new stakeholder.

- [Microservices proposal](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit?usp=sharing) 
  - Very brief discussion. James indicated that perhaps a component information file listing and prototcol bit would be sufficient from his side.
  - I pointed out that we're talking versions not features. So for protocol bits to be used, people would need to be willing for us to have a protocol bit like "mission_protocol_version_3_supported". That is quite different than how protocol capabilities are done now.

- Events interface progress
  - Still considered desirable but next step (prototyping) keeps getting pushed back.
  - Hamish to chase with Beart to get status.

- [Common Flight Modes Microservices](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
  - This has been waiting on Lorenz to do first evolution of spec/requirements.
  - James would like to progress this (and other) large open architectural questions.
 
Discussions not covered:
- [Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station #1146](https://github.com/mavlink/mavlink/pull/1146)
- JulianOes discuss "MAVLink connection semantics
- [#1216 SET_POSITION_HOME: Add frame for local coordinates](https://github.com/mavlink/mavlink/issues/1216)
- [#929 No way to transmit airspeed reference](https://github.com/mavlink/mavlink/issues/929)
  - Propose to close - see comment. 
- [#1234 Add messages for power regulation and temperature status reporting](https://github.com/mavlink/mavlink/issues/1234)
  - FYI, Edwin no longer working on this. Waiting on team member to pick up.

#### AI:

See above!

## Attendees

- HamishW, JulianOes, JonasV, JamesP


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
  - MichaelDb: PR to update `STATUSTEXT_LONG` with fields to allow longer messages. 
  - Minimal or fully specified XML? Direction of defaults? https://github.com/mavlink/mavlink/pull/1100
  - Doc [Mission partial upload/download](https://github.com/mavlink/mavlink-devguide/pull/157) - I need to update further.
  - [COMMAND_INT/MISSION_ITEM_INT definition danger spot](https://github.com/mavlink/mavlink/issues/1090) - MatthiasG
  - [SET/GET message interval clarifications](https://github.com/mavlink/mavlink-devguide/issues/173) - persistence, what stream?
  - Ways to resolve conflicts in requests from multiple sources - GCS, Developer APIs, etc. Both different telemetry rates and safety critical systems. 
-->