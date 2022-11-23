General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Proposal for fast yet simple and fully mavlink conform parameter upload #1918](https://github.com/mavlink/mavlink/issues/1918)
- [Clarifying Euler angle axis order #1917](https://github.com/mavlink/mavlink/pull/1917)
- [MANUAL_CONTROL: Redefine the use of z (throttle) to be independent to vehicle's thrust direction #1922](https://github.com/mavlink/mavlink/pull/1922)
- [Airspeed message: update #1900](https://github.com/mavlink/mavlink/pull/1900) - had a chance to discuss? 
- [component_information_basics: add serial number #1788](https://github.com/mavlink/mavlink/pull/1788) - get it in.

<!-- Last week stuff to review

- [Component metadata - frames](https://github.com/mavlink/mavlink/pull/1908#issuecomment-1309541967)
  - Doesn't make sense to carry metadata in firmware for ardupilot because the required data is not firmware specific
  - The required UI is "more than just metadata" - on ArduPilot some frames require rebooting to enable hidden parameters as part of the firmware setup. That would require custom coding in QGC irrespetive of the metadata.
  - In summary, while desirable, it isn't possible to create a generic airframe setup UI for the current flight stacks interacting with MAVLink, let alone other "unknown stacks".

- [For discussion: changes to standard flight modes #1915](https://github.com/mavlink/mavlink/pull/1915)
  - Agreed advanced flag as hint to UI
  - Much discussion around having info about indented mode alongside current mode - use is not intuitive. Engineers present agree it is a pragmatic solution to problem.
  - AO Beat to update PR, hamis to update RFC.

- [Lat lon field for sim_state should be int32_t #979](https://github.com/mavlink/mavlink/issues/979#top)
  - Not used by PX4.
  - Pros and cons on either solution. Final thinking was that least complicated change is to update the one in common.xml to have two new fiels.
  - AO HamishW to create PR - done in https://github.com/mavlink/mavlink/issues/979



FYI only
- [Common should depend on standard and not visa versa #1905](https://github.com/mavlink/mavlink/pull/1905) - FYI merged, and also live in PX4.
- [Camera Protocol v2 - Remove WIP tracking #1909](https://github.com/mavlink/mavlink/pull/1909) - FYI merged.

Did not discuss.
- component metadata dialect ranges - are there alternatives?
- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
- BATTERY_STATUS_V2 
  - In development.xml
- General discussion on how to manage change better in wip and development.xml.
  - Last action was AO Hamish to see if https://github.com/Auterion/ras-a-testing-suite can be adjusted to perform some generic testing.
-->
<!--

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

Attendees: ? Hamish, BeatK, JamesP, JulianO
