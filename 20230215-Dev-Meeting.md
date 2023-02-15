General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [development: add command to configure SiK radio - #1948](https://github.com/mavlink/mavlink/pull/1948#top)
  - Modify name to be more precise and merge.

- [minimal: Add MAV_STATE_REBOOT_REQUIRED in MAV_STATE #1951](https://github.com/mavlink/mavlink/pull/1951#top)
  - ThomasD - "Generally" the vehicle knowing a reboot is required is a good thing because otherwise the info is stored in GCS, and might be lost through GCS reboot.
  - However this is not a bitmask, its a state - so we don't think it can be used for this purpose.
  - AO update issue and close. 

- [Extend cellular_status msg and add new cellular_modem_info msg for static fields #1945](https://github.com/mavlink/mavlink/pull/1945#top) - can we get conditional approval (ie. cant merge as is common, but we are OK with it in theory).
  - Modulo invalid value setting, looks good. Conditional approval granted.

- [New landing target messages TARGET_ABSOLUTE/RELATIVE #1943](https://github.com/mavlink/mavlink/pull/1943)
  - Who else can we ping? @rishabsingh3003 not commented.
  - Better than what we have is general consensus. Some concern about implementation not happening since it is "complicated".
  - When signed off by the experts we'll let it move into development, but doesn't move across to common without a proper tested implementation.

- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix
  - AO JamesP to see if we can get review from PeterB.

- [COMPONENT_INFORMATION_BASIC- software/hardware version as int #1930](https://github.com/mavlink/mavlink/pull/1930)
  - Display and format - e.g. semver display and github. Flexible alternative.
  - The discussion seems endless. Let's leave as is. The version is completely free format; up to sender and consumer to decide how it is used/interpretted.

- [message_definitions: add all_with_development.xml #1924](https://github.com/mavlink/mavlink/pull/1924)
  - AO: JamesP to talk to PeterB to get movement on https://github.com/ArduPilot/pymavlink/pull/240

Not dealt with

- Prearm command - what's the risk 
  - accidentally disarming. So the command definition should specifically be "can only do from disarmed".
  - In very first use, motor attached to servo.
- [COMPONENT METADATA: translation](https://github.com/mavlink/mavlink/pull/1934) 
      - AO JamesP to outline concerns and reasonable steps Beat or others might take to address them.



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

Attendees: Hamish, JamesP, JulianO, [JonasPerolini](https://github.com/JonasPerolini), Mo [akkawimo](https://github.com/akkawimo),
