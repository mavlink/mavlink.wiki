## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

   - [#1247 VFR_HUD / ATTITUDE_QUATERNION extension for correct display of attitude with tailsitters](https://github.com/mavlink/mavlink/pull/1247)

   - [Should recipient drop packets with a *source* system or component id = 0](https://github.com/mavlink/mavlink-devguide/pull/215). This is invalid id as a source, and might have unexpected effects.


  - [Common Flight Modes Microservices](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
    - Action on Lorenz to do first evolution of spec/requirements.
  - [#1228 common.xml: add AIS message](https://github.com/mavlink/mavlink/issues/1228)
    - Action: JamesP to do due diligence and confirm these are sane.
  - JulianOes Absent did not discuss "MAVLink connection semantics
  - [#929 No way to transmit airspeed reference](https://github.com/mavlink/mavlink/issues/929)
    - JamesP: ArduPilot does not use `NAV_CONTROLLER_OUTPUT`, so will need to investigate how it sends this information in order to surface possible options. 
  - [#1216 SET_POSITION_HOME: Add frame for local coordinates](https://github.com/mavlink/mavlink/issues/1216)
  - JulianO to discuss [microservices proposal](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit). 
  - [#1234 Add messages for power regulation and temperature status reporting](https://github.com/mavlink/mavlink/issues/1234)
  - [#1206 ArduPilot downstream changes](https://github.com/mavlink/mavlink/pull/1206#discussion_r327630936)


<!--
- **MERGED** [#1239 Update OpenDroneId messages to match version 0.8 of the specification](https://github.com/mavlink/mavlink/pull/1239)
  - AO HamishW agree to merge as WIP but requests additional information be added on expected usage patterns before WIP removed
   - Lorenz discussed concerns around authentication being defined end to end, that for practical use range requirement is needed, asked about whether Wifi/Bluetooth can still be used for other purposes while acting as transponder.
   - Lorenz/Gabriel/Soren to connect via email.
- **MERGED** [#1243 MAV_CMD_COMPONENT_ARM_DISARM: Clarify forced arm/disarm](https://github.com/mavlink/mavlink/issues/1243)
  - Confirmed interpretation of requirement and Merged.
- Stefano Alberico outlined new chip for end/end encryption to see where might fit into ecosystem.
  - Not particularly a MAVLink discussion (other than being an option for users who need encrypted comms on MAVLink 2)
  - Lorenz provided product-positioning guidance; in particular that setup and pairing need to be seamless for end user.
- MAVLink 3 Discussion
  - Hamish presented pre-draft of discussion doc. Comments welcome.


-->


## Notes 
### Call 1




#### AI:

See above!

## Attendees

? HamishW, JamesP, Søren Friis, LorenzM, Stefano Alberico, JulianOes, JamesP


<!--
- [#1206 Ardupilot downstream changes](https://github.com/mavlink/mavlink/issues/1206)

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


Discussed:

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