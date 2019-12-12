## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).





[Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station #1146](https://github.com/mavlink/mavlink/pull/1146)

[MAVLinkFTP: Require support of compressed (text) files #1275](https://github.com/mavlink/mavlink/issues/1275)



## Notes 
### Call 1

- [#1280 COMPONENT_INFORMATION discussion](https://github.com/mavlink/mavlink/issues/1280) (and [#1176](https://github.com/mavlink/mavlink/pull/1176))- moving it forward
  - Helping clarify what processes exist to get features in.
  - Next step is to unblock PR (which dev team think looks good). Ollie to fix mavlink dependency and ping Don.
  - Hamish will follow up to get ETA for review if needed.

- [Microservices proposal](https://docs.google.com/document/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit?usp=sharing).
  - HamishW - Characterised JamesP position as a) more than enough protocol bits for us to continue with those for the time being b) current proposal offers nothing really above protocol bits c) still have to establish mechanism for verifying support of different features; proposal not worth discussing until that problem solved.
  - Hamish asked for ideas about how we might solve end to end "what does service support".
    - Assumption is that unless stated explicitly, everything described by system is assumed to be supported.
    - We need a discovery mechanism to determine what optional parts not supported.
    - We require that such a mechanism exist. Ideally we should state and approach that can be used for any service (e.g. ideally it should be part of the microservices definition).
  - Julian pointed out that for gimbal service we have capability mechanism. This provides functionality at level of feature, not message.
    - Hamish; 
      - mission commands a bit different. These can be defined outside of common and there is 1:1 mapping to mav_cmds. 
      - Method should be readily extensible to alternative flight stacks. 
    - How about special message that can be sent to flight stack. Response is supported or not supported, and possibly to detail of parameters. Ideally could exercise actual code paths.
    - OllieW - Why not use component information XML files? 
      - Use scripts to extract information about what is supported not supported. GCS has to find out anyway at least once, but this way that documentation part of the process.
      - needs to be filtered by vehicle type. Could be definition per-vehicle or all vehicles and system has to query type. 
      - Should work at least for features that depend on commands.
    - No specific action came out of this. More thinking required.

- RomanLigocki
  - Update on progress (e.g. has investigated ability of px4 to deliver sufficiently good random number, plans to put certificate on SD card in first instance)
  - Wants to know if can use incompatibility bits for highlighting encryption and new signing.
  - Encrypted messages have to be supported as broadcast as there is no way to open them if in-the-middle system does not have certificate (e.g. routing broken). Suggestion was to use compatibility bits and have externalised target component/system id. 
  - Potential scalability issue with session keys
  - Hamish pointed out that this all sounds good for prototype, but at point there is something more concrete to evaluate would be the point that much more rigour would be applied to the implementation. i.e. worse case the work might not be accepted and compatibility bits not allocated.

- [MAVLinkFTP: Require support of compressed (text) files #1275](https://github.com/mavlink/mavlink/issues/1275)
  - idea is that systems should be able to store XML definition files (e.g. for camera, components etc) as zip files, and that any consumer (e.g. GCS) must be able to handle zipped XML definition files seamlessly based on the file extension. 
  - Generally accepted is "good idea" but only if someone commits to the work, and that work is likely to be accepted by GCS projects (i.e. specifically, that it doesn't put unreasonable dependencies on QGC, currently the only implementer).
  - OllieW has done basic investigation.
  - Julian to look at the libraries already dependencies of QGC to see if one might be fit for purpose.

Discussions not covered.
- [#1264 More support for ICE monitoring](https://github.com/mavlink/mavlink/issues/1264)
  - Asked poster to take PR. As a point of interest, what is trigger to accept vs update dialect message?

- [#929 No way to transmit airspeed reference](https://github.com/mavlink/mavlink/issues/929)
  - Propose to close - see comment. 

- [#1234 Add messages for power regulation and temperature status reporting](https://github.com/mavlink/mavlink/issues/1234)
  - FYI, Edwin no longer working on this. Do we close, or wait to see if gets picked up?

- [Common Flight Modes Microservices](https://docs.google.com/document/d/1LIcfOL3JrX-EznvXArna1h-sZ7va7LRTteIUzISuD8c/edit)
  - Action on Lorenz to do first evolution of spec/requirements.

- JulianOes discuss "MAVLink connection semantics
- [#1216 SET_POSITION_HOME: Add frame for local coordinates](https://github.com/mavlink/mavlink/issues/1216)


#### AI:

See above!

## Attendees

- HamishW, JulianOes, Jonas, RomanLigocki, OllieW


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