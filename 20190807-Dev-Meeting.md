## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).
  - [#1182 Clarify use of multiple batteries](https://github.com/mavlink/mavlink/issues/1182) 
    - SYS_STATUS/HIGH_LATENCY2 - stuck between those who think a compromise safe case can be defined for 2 batteries and those who think either you can't or it is pointless to do so (and we should move to just recommending using BATTERY_STATUS or SMART_BATTERY_STATUS to properly reflect battery behaviour and failsafe).
    - Options (a) leave up to autopilot, (b) make reflect most empty battery, (c) make match a real battery (set by id), (d) make match a real battery (set by user). e) deprecate - can be whatever but marked as "use BATTERY_STATUS/SMART_BATTERY_STATUS instead.


## Notes 
### Call 1

- JulianOes will discuss "MAVLink connection semantics" at next meeting. Expects to provide an overview to JamesP well before the meeting (next week).
- JamesP to continue to push PeterB on reviewing the MAVLink bugs [339](https://github.com/ArduPilot/pymavlink/pull/339) and [338](https://github.com/ArduPilot/pymavlink/pull/338).
  - HamishW to address suggestions against his PR.
- **MERGED** [#1194 Opaque tunnel message](https://github.com/mavlink/mavlink/issues/1194) 
  - Some concern that it might be abused, and questions about why no sequence number (now addressed by OlliW)
  - Agreed to merge as WIP. HamishW to follow up.
- [#1165 Common Flight mode architecture next steps](https://github.com/mavlink/mavlink/issues/1165) and [docs](https://github.com/mavlink/mavlink-devguide/pull/196)
  - JamesP - Flight modes messages/structure reflects PX4 internals, not necessarily best public interface for sharing and setting the information. JulianO agreed. James to comment the spec (Done)
  - JamesP - would prefer to start with a small set of non-contentious flight modes. [Commented here](https://github.com/mavlink/mavlink-devguide/pull/196#issuecomment-518986782)
  - **MERGED** [#1167 Add OpenDroneID messages ](https://github.com/mavlink/mavlink/pull/1167) - Would like to include in own dialect but mavgen support still pending. Approve merging in common.xml as WIP to allow further testing.
- **MERGED** [#1184 Reserving component IDs for private components](https://github.com/mavlink/mavlink/issues/1184) - All agreed to merge. Action on Hamish
- [#1179 Message SCALED_IMU - magnetic field](https://github.com/mavlink/mavlink/pull/1179) - Agreed to use milligaus and add an extension for the battery ID. Action on Hamish
  - Created [#1199 SCALED_IMUn: x,y,zmag units from mT to mgauss](https://github.com/mavlink/mavlink/pull/1199) and [#1200 RAW_IMU: Add id extension to support multiple IMU](https://github.com/mavlink/mavlink/pull/1200) to action this.

- **MERGED** [#1188 Clarify MAV_TYPE usage](https://github.com/mavlink/mavlink/issues/1188) - Agreed makes sense. Merge. Action on Hamish
- **MERGED** [#1189 OPTICAL_FLOW.flow_comp_m_(x/y) units to m/s](https://github.com/mavlink/mavlink/issues/1189) - James no familiarity with this message but says ArduPilot uses radians, incidating that they probably use the other variant of the message. JulianO says code doc for the component that uses it says velocity. Hamish says let's merge - clearly incorrect. 


STILL IN PROGRESS OF BEING UPDATED


#### AI:

See above!

## Attendees

HamishW, JamesP,  JulianO


<!--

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


Discussed:
- [#1171 Mission checksum package](https://github.com/mavlink/mavlink/issues/1171)
  - Idea and implementation good in theory, but problematic because new command will be rejected by existing firmware, and the solution of using a compatibility bit is not really scalable.
  - Proposal is that we implement the [MAVLink Microservices Versioning protocol](https://docs.google.com/document/u/1/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit) - argument being that this is what it was designed for and will allow us to solve these sorts of problems "as a class". Mission hash is a good test case as mission hash is worthwhile, and this sort of use was not what compatibility bit was designed for.
  - JamesP suggested that he'd like to see prototype of versioning before we could fully commit. Also concerned that ArduPilot might not feel it worthwhile to implement. 
  - JamesP Also that ArduPilot supports partial and dynamic mission waypoint generation - so implementing this might be resisted by some users. Lorenz pointed out that they don't have to implement this feature - that is a benefit of the protocol - using system can check whether flight stack supports it.
  - AI JonasV and JulianO to start looking at this in 4 weeks, and plan to deliver prototype versioning protocol in 3 months. 

- [#1178 Add PROTOCOL_VERSION and friends to minimal.xml](https://github.com/mavlink/mavlink/issues/1178)


-->

<!-- Actions to fully close out from previous weeks
- [Common Flight Modes proposal](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
- [#1159 Proposal for an opaque, tunnel message](https://github.com/mavlink/mavlink/issues/1159)
- Add routing C++ code example: It is too hard for the average developer to figure out how to do routing without full parsing. Addresses #1092 and action item taken by Julian and Lorenz
- Manual control extensions: Need additional fields, but should stay well-defined (#1147)
- Charging station autopilot type (#1146): Preferred approach is to instead introduce a vehicle type "charging station" which then can be built out generically
- [Add Open Drone ID messages](https://github.com/ArduPilot/mavlink/pull/98) - Upstreaming these messages is considered welcome on the call.

- [#714 Add C++11 headers to c_library_v2](https://github.com/mavlink/mavlink/pull/714) - probably better to create a CPP library. AI @Lorenz to create this.
- [#1138 common: add ACCELERATION message](https://github.com/mavlink/mavlink/pull/1138) - @Lorenz propose LOCAL_POSITION_NED_COV as alternative.
- [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/pull/1146) - Needs more detailed discussion in dev call. [Invited them to attend](https://github.com/mavlink/mavlink/pull/1146#issuecomment-496816265)

* Status updates

Discussed [Common Flight Modes proposal](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
- Proposal is pre-alpha/early thinking
- Idea is that:
  - there are a few common flight modes across every stack - mission, position hold, loiter. We would like to make these part of the spec so that a GCS could implement them without having to know anything about the flight stack. 
  - Custom modes could be defined in an definition file (like camera API) so that a GCS could provide a UI without having to understand the semantics.
  - Hope to further refine the idea in the next call. 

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