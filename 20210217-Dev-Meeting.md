## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


Agenda

- [Discussion: COMPONENT_INFORMATION extension #1588](https://github.com/mavlink/mavlink/issues/1588)
- [Component Info](https://mavlink.io/en/services/component_information.html)
  - FYI new docs
  - Let's not manage files through MAVLink. Mandate "softly" that they use independent github hosting. 
- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500#issuecomment-719012383) - can we progress this?
- [GPS_RTCM_DATA microservice is not documented](https://github.com/mavlink/mavlink/issues/1557) - anyone know anything about this?
- [Support for 2 airspeed sensors](https://github.com/mavlink/mavlink/issues/1584)
- [Add MAV_VTOL_STATE_QC field #1569](https://github.com/mavlink/mavlink/pull/1569) - Easy but perhaps confusing?
- [Add battery faults flags for wrong firmware and battery models #1577](https://github.com/mavlink/mavlink/pull/1577) - all OK with this?


<!--
- UAVCAN/MAVLink integration via Component ID
  - Waiting on more discussion within respective development teams. Discuss again next meeting.
- [Component info](https://github.com/mavlink/mavlink-devguide/pull/311) Hosting of component definition files
  - Requirement is that devices are not bricked/unusable if manufacturer ceases operation. Either devices must be able to function without files, devices must host their own files, or these must be hosted somewhere that is considered reliable. 
  - JamesP suggested on Github (in new mavlink sub repo). We consider this "reliable". 
  - Lorenz suggested can we have manufacturer first, with github fallback? AO Hamish to ask Beat thoughts on that.
  - Will require some com structure - e.g. and all files should move here. 
  - AO Hamish to create repo PR. 
  - AO to ask about need for the XZ compression library. Note, Beat says everything is done for PX4 at build time, so this not something in the autopilot.
- [ack waypoints may violate no-fly zone #1566](https://github.com/mavlink/mavlink/pull/1566) 
  - The suggestion is cool but has a problematic edge case - upload of plan from a GCS?
  - Need testing and discussion with GCS to understand the impact.
  - **[DONE](https://github.com/mavlink/mavlink/pull/1566#issuecomment-772887051)** :AO HamishW to ask about testing/options
- Github Action to create C mavlink lib repos for MAVLink 1 and Mavlink 2.
  - **DONE** AO JulianO to take care of (transferred from Lorenz)
- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563) - do we want to support
  - James to talk to PeterB re way forward here. Probably suggest that they write a Julia implementation.
- [If I define a message with NO field, the generated source file would have mistakes in compile. #1567](https://github.com/mavlink/mavlink/issues/1567) 
  - not a defect. 
  - **DONE** AO HamishW to close
- [Adding external dialects (such as STorM32.xml or OpenHD.xml)](https://github.com/mavlink/mavlink/pull/1537#issuecomment-772104812) - can we sign off?
  - Yes. This looks pretty good and is "as discussed". Agree might not be as welcoming as it could be. Let's get it in and modify if that proves to be a problem.
  - **[DONE](https://github.com/mavlink/mavlink/pull/1537#issuecomment-772893479)** AO HamishW - post this to issue.

- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - 
  - Discussion not held. Carrying over. (as discussed I added a [note here](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-763966863) and in [slack here](https://px4.slack.com/archives/C52DXKYLV/p1611179035012500)).
- [FTP protocol incompatibilities](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-747106646) 
  - PX4 and ArduPilot now appear aligned, but this is not testable as FTP UI removed while being updated.
  - **DONE** AO JulianO to align MAVSDK.
- [common.xml: Do not deprecate MAV_CMD_NAV_FENCE_RETURN_POINT. it is he… #1539](https://github.com/mavlink/mavlink/pull/1539) 
  - James. Please remove deprecation but update description on how/where it should be used. 
  - **[DONE](https://github.com/mavlink/mavlink/pull/1573)** AO HamishW to take care of that.
- [Proposal for extending COMMAND_LONG to allow for arbitrary param types #1523](https://github.com/mavlink/mavlink/issues/1523) - can we progress this.
  - Generally we can't see this being done without significant break. We love the thinking through.
  - This should therefore become part of the MAVLink 3 "mix" along with other discussion items (like others, discussed [here](https://github.com/mavlink/mavlink/wiki/20190612-Dev-Meeting).)
- Move call from Zoom to Jitsi
  - AO Hamish To ask Ramon
- [Routing helper function](https://github.com/mavlink/mavlink/issues/1166) - can we move it along?
  - **DONE(( AO Hamish to add call to action on slack.
  
Not covered from Agenda:
- Start cleanup of common.xml (the easy ones?)
  - Recreate standard by moving common so we get git history?

--->

## Notes



Attendees: ?HamishW, JamesP, Lorenz, JulianO, MattiasG