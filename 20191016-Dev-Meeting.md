## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).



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

- **DONE** [Should recipient drop packets with a *source* system or component id = 0](https://github.com/mavlink/mavlink-devguide/pull/215). This is invalid id as a source, and might have unexpected effects.
  - QGC was sending 0 component source id for some camera-related calls. This is fixed but obviously not accepting/dropping packets means not supporting older QGC in this respect.
  - Docs updated to state value of 0 must not be used.
  - In future, dropping such packets recommended in order to make issue clear during testing.
  - Action: HamishW to make above clear (Done - decided warning against strong enough).
- **DONE/MERGED** [#1247 VFR_HUD / ATTITUDE_QUATERNION extension for correct display of attitude with tailsitters](https://github.com/mavlink/mavlink/pull/1247)
  - Concern why need rates in a VFR_HUD message. Want to ask what is purpose
  - If rates not needed and this really is for HUD then probably use VFR_HUD. If rates are needed propose new message VFR_HUD_2 with all the fields.
  - Action: HamishW ask for clarification. 
- [#1228 common.xml: add AIS message](https://github.com/mavlink/mavlink/issues/1228)
  - Action: JamesP still hoping to do due diligence and confirm these are sane.
- [#929 No way to transmit airspeed reference](https://github.com/mavlink/mavlink/issues/929)
  - JamesP: ArduPilot investigated. ArduPilot DO use `NAV_CONTROLLER_OUTPUT`. We will discuss options again when he is fully present in 2 weeks. 

- [Microservices proposal](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit?usp=sharing).
  - Discussed improvements in terms of handshaking and getting all supported versions.
  - Hamish had comments but plans to accept most of them.
  - Action: HamishW to iterate
- [#1206 ArduPilot downstream changes](https://github.com/mavlink/mavlink/pull/1206#discussion_r327630936)
  - This had problematic downstream changes. JamesP agreed to follow up.

- [#1234 Add messages for power regulation and temperature status reporting](https://github.com/mavlink/mavlink/issues/1234)
  - JulianOes to review in coming weeks. James to test if has any constraints in terms of implementation.

- **[DONE](https://github.com/mavlink/mavlink/pull/1249)** [#1248 Pl clarify targets in stream/request messages](https://github.com/mavlink/mavlink/issues/1248)
  - Dev team sees as edge case given that most messages are broadcast, so you have to broadcast, and generally for the other cases the intent is obvious.
  -  Also that that setting to a direct target for high rate streaming not particularly helpful because the messages are still sent/received on all systems. Also setting the interval only applies to current channel.
  - But acknowledge there are potential cases where user might choose to set this. So lets do so. 
  - Action: HamishW to create PR

Did not discuss:
- [Common Flight Modes Microservices](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
  - Action on Lorenz to do first evolution of spec/requirements.
- JulianOes discuss "MAVLink connection semantics
- [#1216 SET_POSITION_HOME: Add frame for local coordinates](https://github.com/mavlink/mavlink/issues/1216)

#### AI:

See above!

## Attendees

HamishW, JamesP, JulianOes, Jonas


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