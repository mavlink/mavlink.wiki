## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

Agenda
- Start cleanup of common.xml (the easy ones?)
  - Recreate standard by moving common so we get git history?
- UAVCAN/MAVLink integration - Lorenz
  - [Component info](https://github.com/mavlink/mavlink-devguide/pull/311) - anything to add/ hosting of files/ Feedback from Beat.
- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563) - something we want to support, and if so, in what way?
- [ack waypoints may violate no-fly zone #1566](https://github.com/mavlink/mavlink/pull/1566) - problem for a GCS?
- [Adding external dialects (such as STorM32.xml or OpenHD.xml)](https://github.com/mavlink/mavlink/pull/1537#issuecomment-772104812) - Minor points/can we sign off?
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Any progress Lorenz? (as discussed I added a [note here](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-763966863) and in [slack here](https://px4.slack.com/archives/C52DXKYLV/p1611179035012500)).
- [FTP protocol incompatibilities](https://github.com/mavlink/mavlink-devguide/issues/301#issuecomment-747106646) - James confirm this now aligned (issue was closed)
- [common.xml: Do not deprecate MAV_CMD_NAV_FENCE_RETURN_POINT. it is he… #1539](https://github.com/mavlink/mavlink/pull/1539) - Impact of this on ArduPilot?



## Notes


Attendees: ?HamishW, JamesP, Lorenz, JonasV