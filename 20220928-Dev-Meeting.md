## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

- [MOTOR_INFO message #1895](https://github.com/mavlink/mavlink/pull/1895) - asset tracking?
- [MAV_CMD_COMPONENT_ARM_DISARM - support for prearm #1896](https://github.com/mavlink/mavlink/pull/1896)
- [HIL message support for airflow sensor #1893](https://github.com/mavlink/mavlink/pull/1893) - does this make sense?
- [Support a return to default speed for DO_CHANGE_SPEED #1890](https://github.com/mavlink/mavlink/pull/1890) - All OK? Better way?
- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_ #1737](https://github.com/mavlink/mavlink/pull/1737) - BODY to UXV, LOCAL to HOME? Others?
- [MISSION_CHECKSUM](https://mavlink.io/en/messages/development.html#MISSION_CHECKSUM) - [ArduPilot#20834](https://github.com/ArduPilot/ardupilot/pull/20834)
  - Update


Follow ups
- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - Discussed options to tidy this
- Discussion of high latency messages integration
- [Jump commands - can only be used in missions #1871](https://github.com/mavlink/mavlink/pull/1871)
- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - Brief discussion - not supported on ArduPilot. Supported on PX4 but not exposed in QGC.
- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian - Needs to follow up with OllieW

<!--
These are waiting on feedback:
- [Add HEXADECAROTOR #1864](https://github.com/mavlink/mavlink/pull/1864#)
- [Add post-landed behavior setting for NAV_LAND command #1867](https://github.com/mavlink/mavlink/pull/1867)
  - Any progress
  
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees:  ?Hamish, Roman, Bradly M