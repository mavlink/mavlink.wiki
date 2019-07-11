## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/labels/Dev%20Call).


Discussed:
- [#1171 Mission checksum package](https://github.com/mavlink/mavlink/issues/1171)
  - Idea and implementation good in theory, but problematic because new command will be rejected by existing firmware, and the solution of using a compatibility bit is not really scalable.
  - Proposal is that we implement the [MAVLink Microservices Versioning protocol](https://docs.google.com/document/u/1/d/1zK_JcJbhtbRA3W0MgnXSNWMUxOcBu6vXocrjZVMXki4/edit) - argument being that this is what it was designed for and will allow us to solve these sorts of problems "as a class". Mission hash is a good test case as mission hash is worthwhile, and this sort of use was not what compatibility bit was designed for.
  - JamesP suggested that he'd like to see prototype of versioning before we could fully commit. Also concerned that ArduPilot might not feel it worthwhile to implement. 
  - JamesP Also that ArduPilot supports partial and dynamic mission waypoint generation - so implementing this might be resisted by some users. Lorenz pointed out that they don't have to implement this feature - that is a benefit of the protocol - using system can check whether flight stack supports it.
  - AI JonasV and JulianO to start looking at this in 4 weeks, and plan to deliver prototype versioning protocol in 3 months. 

- [#1178 Add PROTOCOL_VERSION and friends to minimal.xml](https://github.com/mavlink/mavlink/issues/1178)
  - Clarification of standard.xml, minimal.xml and common.xml.
    - Minimal. The minimal set to establish a MAVLink link to something. 
    - Standard. The set of messages that are well understood, implemented in many real systems in the same way, managed, and near stable - ie the main microservices. Nothing "work in progress:.
    - Common.xml. A set of messages/services that people are expected to target, but that have not been broadly adopted and might still change. 
  - We'd like many message to move from Common to Standard, tidy up common to remove "cruft", minimal should be a subset of standard. This should be managed using public process.
  - AI HamishW to create issue around which we can discuss this. 
  - This particular item can be merged.

- [#1176 COMPONENT_INFORMATION](https://github.com/mavlink/mavlink/issues/1176) and [#1169 Support for a component version](https://github.com/mavlink/mavlink/issues/1169)
  - Considered a good idea, but not yet fully reviewed/discussed by Julian
  - Needs to be tested against some real use cases, e.g. camera to see where it might work/not work.
  - JamesP looping in PeterBarker to see if he can contribute.

- [#1167 Add OpenDroneID messages](https://github.com/mavlink/mavlink/issues/1167)
  - JamesP. This should be paused - messages still in Flux / too early. Some interest as it appears t use the same message set as Google Wing (which provides "ok to fly" info as approved by Australian Gvt).
  - Lorenz concerned the openDroneId team perhaps not got sufficient resource or sufficiently embedded in industry to get traction and solve these issues. Not clear scope of what they are doing - we see more value on collaborating on things like security model. 
  - AI Lorenz, JamesP, TomPettinger to set up meeting and see if we can better understand project goals and direction. 

- [#1168 PARAM_EXT_SET and PARAM_EXT_VALUE not correctly truncated](https://github.com/mavlink/mavlink/issues/1168)
  - JulianO Yes, not well designed, but already too late to just change.
  - For camera case where this is mostly used there is a good link. So in real cases it will not be swallowing up the whole bandwidth - or if it is you have bigger problems that fixing this message will not fix.
  - We hope that this will get fixed by next iteration of param protocol. Will not do anything about it now.


Did not address these agenda items. :

  - [#1166 Add helper function for routing](https://github.com/mavlink/mavlink/issues/1166)
  - [#1159 Proposal for an opaque, tunnel message](https://github.com/mavlink/mavlink/issues/1159)
  - [#1147 Manual Control add 4 more joystick axes (channels 5-8)](https://github.com/mavlink/mavlink/issues/1147)
  - [#1146 Add a constant to MAV_AUTOPILOT for a COEX Pelican charging station](https://github.com/mavlink/mavlink/issues/1146)
  - [#1132 Geofence breach status missing](https://github.com/mavlink/mavlink/issues/1132)
  - [#1130 Deprecate DO_MOUNT_CONTROL_QUAT](https://github.com/mavlink/mavlink/issues/1130)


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


## Notes 
### Call 1
Discussed the following issues




#### AI:

See above!

## Attendees

HamishW, JamesP,  JulianO, Lorenz, Stone, @holmnikolaj !