## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).



## Notes

- FENCE_STATUS - what do we need for the geofence "running" protocol? 
  - Is used in ArduPlane but not really seen as essential/part of core protocol. Essentially geofence protocol defines what can be uploaded (form of a plan) and there is an assumption that the fence will act according to those instructions, but how it acts is defined by the flight stack. 
  - AO hamish to update https://px4.slack.com/archives/C52DXKYLV/p1614729704024500?thread_ts=1614698238.024000&cid=C52DXKYLV

- [Discussion: COMPONENT_INFORMATION extension #1588](https://github.com/mavlink/mavlink/issues/1588)
  - General discussion around UAVCAN design
  - AO to defer to next meeting and get Beat along. 

- [Component Info](https://mavlink.io/en/services/component_information.html)
  - Quick overview by hamish of proposed change to protocol
  - Did not cover mavlink hosting of data.

- [Support for 2 airspeed sensors](https://github.com/mavlink/mavlink/issues/1584)
  - Design of message covered.
  - [DONE](https://github.com/mavlink/mavlink/pull/1602) AO hamish to post PR.

- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563)
  - AO update close message. 

- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500#issuecomment-719012383)
  - AO post comment about next steps/invite to meeting.

Not covered
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Carry over
- Start cleanup of common.xml (the easy ones?)   - Recreate standard by moving common so we get git history?


Attendees: HamishW, JulianO, MertAskin, JamesP, Lorenz