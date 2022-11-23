General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- From Beat: Can we include all.xml in QGC? 
  - As long as we don't end up with development.xml in releases:
  - AO Julian create mechanism. Done: [message_definitions: add all_with_development.xml #1924](https://github.com/mavlink/mavlink/pull/1924)

- [Clarifying Euler angle axis order #1917](https://github.com/mavlink/mavlink/pull/1917)
  - Correct thing to do is to add authoratitive link, but we've had trouble finding that in past in frame discussions.
  - This looks "no worse", and might help some people.
  - AO HamishW - merge.

- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - AO JamesP to clarify needs.
  - If no response before next meeting, AO on Roman to update new message as formal proposal for James to take to APM dev call.

- [Airspeed message: update #1900](https://github.com/mavlink/mavlink/pull/1900)
  - AO JamesP to talk to Peter in person about this and resolve it.

- [component_information_basics: add serial number #1788](https://github.com/mavlink/mavlink/pull/1788)
  - JulianO 
    - idea is that you shouldn't have to do MAVFTP just to get basic component info.
    - no longer any pull for this from original customer.
    - Doesn't particularly like duplication
    - Not sure what rules should be for extending
    - Doesn't have strong opinions
  - HamishW 
    - good to have basic info on components like this rather than forcing use of component information.
    - doesn't matter if it is big. It isn't streamed but is requested. If you don't get mavftp info, then you can choose to use this.
    - Extending OK for that reason.
  - AO Hamish to merge in development.

- [Proposal for fast yet simple and fully mavlink conform parameter upload #1918](https://github.com/mavlink/mavlink/issues/1918)
  - ArduPilot very unlikely to do this.
    - Already have a solution that works for the case. Would have to keep the mavftp based solution, so this would be a cost in firmware, development, and additional maintenance.
    - Not seen as providing anything particularly "additional" that makes above cost worth it.
    - Adds "yet another interface" for people to target.
  - PX would more likely adopt ArduPilot solution (ThomasD - Auterion, JulianO - freelance/maintainer)
    - MAVFTP solid base of code that can easily be reused.
    - We might consider a more generic streaming protocol and base MAVFTP and parameters on it, but then we'd also have to define protocols etc to package the messages. Might be worth doing, but not for this case.
    - Param code has been historically hard to get right and been flaky in implementations. Adding more code to that seems risky.
  - HamishW
    - MAVFTP seems a big burden to put on component developers.
    - If we use MAVFTP we still have to keep parameter protocol and extended param protocol
    - This gives us a path to a compatible parameter protocol combining all the others, eventually dropping the fragmentation.
  - AO let Ollie et al know, close issue.

- [changes to standard flight modes #1915](https://github.com/mavlink/mavlink/pull/1915)
  - Discuss the base_mode case - OK with removing. Only an issue if we ever remove this from HEARTBEAT. At that point many bigger changes would be happening.

Did not discuss:

- [MANUAL_CONTROL: Redefine the use of z (throttle) to be independent to vehicle's thrust direction #1922](https://github.com/mavlink/mavlink/pull/1922)

<!--
Did not discuss.
- component metadata dialect ranges - are there alternatives?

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

Attendees: Hamish, JamesP, JulianO, ThomasDebrunner
