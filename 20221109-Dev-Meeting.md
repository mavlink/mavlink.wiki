General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [For discussion: changes to standard flight modes #1915](https://github.com/mavlink/mavlink/pull/1915)
- [Lat lon field for sim_state should be int32_t #979](https://github.com/mavlink/mavlink/issues/979#top)
- component metadata dialect ranges - are there alternatives?


- [Common should depend on standard and not visa versa #1905](https://github.com/mavlink/mavlink/pull/1905) - FYI merged, and also live in PX4.
- [Camera Protocol v2 - Remove WIP tracking #1909](https://github.com/mavlink/mavlink/pull/1909) - FYI merged.


<!--
- [Winch extended support #1899](https://github.com/mavlink/mavlink/pull/1899)
  - This particular case is a gripper - it is separate functionality grafted to same hardware.
  - Were it integrated with normal winch behaviour then it could be done either as a gripper or as an integrated instruction.
  - We'd take proposals on that if there is a stakeholder that has a hook like that.
  - AO HamishW to update the issue

- [Add note about endianness in serialisation #491](https://github.com/mavlink/mavlink-devguide/pull/491#top)
  - Very few systems are endian, so this note probably doesn't need to say as much.
  - AO HamishW to cut it down to just mention the over the wire endianness.

- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - AO Auturgy to take to the ArduPilot devcall.

- [Airspeed message: update #1900](https://github.com/mavlink/mavlink/pull/1900)
  - How is data to be used? If this is always for display then perhaps should be CAS and not include the pressure info.
    If this is for something else then we need to understand what that is to know what the values should be.
  - AO JamesP to query.

- [HIL message support for airflow sensor #1893](https://github.com/mavlink/mavlink/pull/1893)
  - It would be nice to separate the HIL messages into their own dialect file.
  - General problem still exists that this makes standardization less likely.
  - Unless we have a px4.xml this would still have to be pulled into common.
  - No AO at this time.

- BATTERY_STATUS_V2 
  - Remove capacity remaining? https://github.com/dronecan/DSDL/pull/7#discussion_r1000957711
    - No. A power monitor based battery would then have no way to indicate full battery without being forced to send the smart battery info. We don't want that to be a requirement.
  - How to handle battery slots requirement
    - Not a requirement without a clear stakeholder and use case. We don't have that.
    - But we think it could be done as a field on SMART_BATTERY_INFO if needed. 
    - Do nothing for now.
  - Interesting discussion on how to manage multi-battery systems.
    - PX4 just uses lowest battery voltage to trigger warning. Simplistic.
    - ArduPilot supports a battery function to indicate that subsequent ids are "synthesized sum" - so batteries are assumed to be in parallel, but if you see this particular function, the following batter ids are treated as "in series". 
    - PX4 might do this with something like component information IMO.

- General discussion on how to manage change better in wip and development.xml.
  - Not much concrete other than "yes, we need to purge it from common"
  - Let's do investigation and see if we can establish some "standard" stuff.
  - AO Hamish to see if https://github.com/Auterion/ras-a-testing-suite can be adjusted to perform some generic testing.

- Disentangle long running commands? https://github.com/PX4/PX4-Autopilot/pull/20331#discussion_r1005095865
  - Discussed a bit as part of above.
  - It is a limitation of protocol that you can't have multiples of the _same_ command active at a time.
  - It is very useful but perhaps could have been done in a more compatible way.
  - Yes, needs to be no longer WIP if there are implementations.

-->

<!--

- [MAVLink 2.1 a'la tridge](https://github.com/mavlink/rfcs/pull/20)
  - Sounds awesome. Doesn't conflict with other ideas around this.
  - ThomasDb agreed to review and see if he can find holes.
  - JamesP points out the intent was to prototype first. May be some issues to iron out.
  - Lots of other discussions about touch points with web technologies that do not impact the proposal.
  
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

Attendees:  ?Hamish, ThomasDb, JamesP, JulianO
