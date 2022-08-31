## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- Discussion around possible IP transports - WebRTC, HTTP/3 etc.

- [MAV_CMD_DO_SET_MISSION_CURRENT - allow mission resetting](https://github.com/mavlink/mavlink/pull/1870)
  - AO Hamish Merge.

- [common: extend MISSION_CURRENT #1869](https://github.com/mavlink/mavlink/pull/1869)
  - JulianO added to PX4 list to implement

- [common.xml:TIMESYNC docs and extensions #1878](https://github.com/mavlink/mavlink/pull/1878)
  - AO Hamish Merge (approved ArduPilot)

- [minimal: try to make component ID less confusing](https://github.com/mavlink/mavlink/pull/1876)
  - AO Hamish Merge (note, did some further tidy up).

- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - FYI still in discussion - not sure what ardupilot does. WickedShell to comment tomorrow. 


- [MISSION_CHECKSUM](https://mavlink.io/en/messages/development.html#MISSION_CHECKSUM)
  - AO JamesP to ask PeterB to test cost of Checksum on ArduPilot. 

- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - Brief discussion - not supported on ArduPilot. Supported on PX4 but not exposed in QGC.

- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian - Needs to follow up with OllieW

- [Adding additional remote ID message definitions #1865](https://github.com/mavlink/mavlink/pull/1865)
  - FYI "v2" of ODID messages is on hold


<!--
These are waiting on feedback:
- [Add HEXADECAROTOR #1864](https://github.com/mavlink/mavlink/pull/1864#)
- [Add post-landed behavior setting for NAV_LAND command #1867](https://github.com/mavlink/mavlink/pull/1867)
  - Any progress
  
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees: Hamish, JulianO, JamesP, Thomas Debrunner