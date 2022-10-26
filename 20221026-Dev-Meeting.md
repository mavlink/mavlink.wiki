General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Winch extended support #1899](https://github.com/mavlink/mavlink/pull/1899)
  - More info provided. IMO it is a gripper - it is separate functionality grafted to same hardware.
  - That said, I do think gripper should have release functionality for a mechanised hook, if only so it can report the state of the winch as locked or unlocked (grippers to not report state). But not until we have a stakeholder who can test it.
    Anyone can use a gripper now for this purpose if they want.

- [Add note about endianness in serialisation #491](https://github.com/mavlink/mavlink-devguide/pull/491#top) - is this correct?

- [HIL message support for airflow sensor #1893](https://github.com/mavlink/mavlink/pull/1893) - new message actually probably makes sense, but can we make this selectable/optional if not everyone uses it for simulation.
  - e.g. `PX4_HIL.xml` or `simulator.xml`. Depends a bit on whether they are usefully common (in the old sense), or an antipattern.

- [Airspeed message: update #1900](https://github.com/mavlink/mavlink/pull/1900) - last minute comments?
  - CAS being sent. Can this go in now?
  - How is data to be used?

- Development.xml 
  - Need to be able to break messages in there - ending up in releases or being used for design.
  - Development can't be default setting for flight stack
  - propose add WIP with time to each message, and review/flush them after 2 months if not clear timeframe for implementation provided.
  - At that point they move into common, autopilot dialect, or get deleted. No clingons.
  - Ditto WIP.

- Disentangle long running commands? https://github.com/PX4/PX4-Autopilot/pull/20331#discussion_r1005095865

<!--

- [MAVLink 2.1 a'la tridge](https://github.com/mavlink/rfcs/pull/20)
  - Sounds awesome. Doesn't conflict with other ideas around this.
  - ThomasDb agreed to review and see if he can find holes.
  - JamesP points out the intent was to prototype first. May be some issues to iron out.
  - Lots of other discussions about touch points with web technologies that do not impact the proposal.
  
- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - Concerns this is complicated and error prone - justifiable case for new message.
  - AO Auturgy to propose what he'd like to see in a new message.
  - HW: Added discussion to issue here: https://github.com/mavlink/mavlink/pull/1875#issuecomment-1276865634




- [add vendor specs for cubepilot #1901](https://github.com/mavlink/mavlink/pull/1901) 
  - Not happy about this - it's lazy. 
  - MAVLink can't stop autopilots accepting this stuff, so we need to be more rigorous about stopping it getting into dialects in the first place.

- Mission_CHECKSUM - provide update on design as checksum can't work (cannot match if generated on GCS and flight stack in Ardupilot).  Last issues is support for streaming the geofence/rally point part.
  - Updated plan 13/10/2022
    - unique ID for part of plan generated as mission/geofence/rally point is loaded. The ID is opaque to the GCS. This will effectively be a checksum, but not useable as one from GCS point of view.
    - UID is returned in the MISSION_ACK (extended with new field). This tells GCS that its mission (or other plan) was uploaded and what the ID is.
    - MISSION_CURRENT is extended with uid field and type field. It is emitted on part of plan changing, and streamed with the UID/type changing in cycle.
    - Less flash used. No additional message. GCS knows the current value. 

- [MAV_CMD_BATTERY_RESET move to common #1897](https://github.com/mavlink/mavlink/pull/1897)
  - Thomas "it works for ardupilot, would probably work for PX4 unchanged". "PX4 work on fuel systems has just started"
  - No need for it to move right now but no objection.
  - Hamish would rather wait and see. Closing because it can't be common unless there is a commitment to implement in PX4.

- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19) - quick update
-->

<!--

Follow ups - Not done.

- [Jump commands - can only be used in missions #1871](https://github.com/mavlink/mavlink/pull/1871)
- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - Brief discussion - not supported on ArduPilot. Supported on PX4 but not exposed in QGC.
- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian - Needs to follow up with OllieW
-->

<!--
These are waiting on feedback:
- [Add HEXADECAROTOR #1864](https://github.com/mavlink/mavlink/pull/1864#)
- [Add post-landed behavior setting for NAV_LAND command #1867](https://github.com/mavlink/mavlink/pull/1867)
  - Any progress
  
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees:  ?Hamish, ThomasDb, JamesP, Yuri K
