General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [common.xml: add fuel_pressure ext. to EFI_STATUS #1938](https://github.com/mavlink/mavlink/pull/1938)
- [common.xml: fix typos in AIS_TYPE enumerate #1939](https://github.com/mavlink/mavlink/pull/1939)

- [COMPONENT METADATA: translation](https://github.com/mavlink/mavlink/pull/1934) 
  - This is implementation of the translation behaviour previously discussed
    (.ts files hosted on internet (github), summary file for translations is linked from general metadata, GCS caches translations and re-checks for changes every 3 days)
  - Schema etc looks right, but I am not an expert.
  - What's needed to get this in?
- [Changes to standard flight modes #1915](https://github.com/mavlink/mavlink/pull/1915)
  - all agreed except "user selectable mode" - now makes sense to me vs advanced mode.
    - we already accepted fallback modes. If you accept some fallback modes should not be user selectable ever, then this has clear value.
  - ThomasD and I don't think should allow overriding of name text for standard modes.

- [COMPONENT_INFORMATION_BASIC- software/hardware version as int #1930](https://github.com/mavlink/mavlink/pull/1930)
  - no to custom name - not desperate to implement everywhere
  - [enum vs formatted in field?](https://github.com/mavlink/mavlink/pull/1930#discussion_r1048052945)

--- Not dealt with last meeting ---

- [message_definitions: add all_with_development.xml #1924](https://github.com/mavlink/mavlink/pull/1924) - how we progress
  - Prefer not to modify the XML but use the WIP tag properly.
  - AO: JamesP to talk to PeterB to get movement on https://github.com/ArduPilot/pymavlink/pull/240


- Prearm command - what's the risk 
  - accidentally disarming. So the command definition should specifically be "can only do from disarmed".
  - In very first use, motor attached to servo.
--> 

<!--

- [Proposal for mavlink radio links & receivers: Concept and set of new messages](https://github.com/mavlink/mavlink/issues/1921#top)
  - Yes, needs to be revisited.
  - All the radio systems have quite distinct management information.
    - Might not be a popular choice but perhaps they all need their own status messages.
    - At least some "generic LQ" indicator for QGC display desirable.
    - For configuration, might be worth doing with a parameter configuration UI a'la camera definition files.


FYIs

- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875) - FYI closed and asked for new "clean" version.





Did not discuss:

- [MANUAL_CONTROL: Redefine the use of z (throttle) to be independent to vehicle's thrust direction #1922](https://github.com/mavlink/mavlink/pull/1922)



-->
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

Attendees: ? Hamish, JamesP, JulianO