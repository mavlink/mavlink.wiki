## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


Agenda

- Jitsi - welcome
- [MAV_CMD_NAV_FENCE_RETURN_POINT](https://github.com/mavlink/mavlink/pull/1573) - OK?
- [Discussion: COMPONENT_INFORMATION extension #1588](https://github.com/mavlink/mavlink/issues/1588)
- [Component Info](https://mavlink.io/en/services/component_information.html)
  - FYI new docs
  - Let's not manage files through MAVLink. Mandate "softly" that they use independent github hosting. 
- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500#issuecomment-719012383) - can we progress this?
- [GPS_RTCM_DATA microservice is not documented](https://github.com/mavlink/mavlink/issues/1557) - anyone know anything about this?
- [Support for 2 airspeed sensors](https://github.com/mavlink/mavlink/issues/1584)
- [Add MAV_VTOL_STATE_QC field #1569](https://github.com/mavlink/mavlink/pull/1569) - Easy but perhaps confusing?
- [Add battery faults flags for wrong firmware and battery models #1577](https://github.com/mavlink/mavlink/pull/1577) - all OK with this?
- [ack waypoints may violate no-fly zone #1566](https://github.com/mavlink/mavlink/pull/1566) - FYI probably IMO a bad idea.
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Carry over
- Start cleanup of common.xml (the easy ones?)
  - Recreate standard by moving common so we get git history?

<!--
- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563) - do we want to support
  - James to talk to PeterB re way forward here. Probably suggest that they write a Julia implementation.




  
Not covered from Agenda:


--->

## Notes



Attendees: HamishW, JulianO, Robert, Beat (apologies JamesP, Lorenz)