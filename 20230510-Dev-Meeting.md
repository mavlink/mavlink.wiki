General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [common.xml: Add MAV_RESULT_COMMAND_LONG_ONLY and MAV_RESULT_COMMAND_INT_ONLY to MAV_RESULT #1982](https://github.com/mavlink/mavlink/pull/1982#top)
  - Any objections

- [mavschema.xsd - max, min, increment on field #811](https://github.com/ArduPilot/pymavlink/pull/811 )
- [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
- Range validation - XSD v1.1


<!-- 

- [RFC16: Standard Modes: Metadata support/overrides and dynamic modes #23](https://github.com/mavlink/rfcs/pull/23#top)
  - Argument for:
    - Standard mode definitions very broad because they have to cover existing implementations.
    - They are considered sufficient for an unknown GCS to be able to provide adequate support.
    - This allows an autopilot to provide better information about the particular implementation (within the broad scope of the standard mode).
    - This allows alternative implementations of standard modes to be provided at runtime (only one at a time).
    - Also happens to allow custom modes to be supported at runtime, and to have metadata.
  - Concerns that it makes a simple concept more complicated.
    This might discourage adoption, or misuse.
  - No particular concerns with the implementation (so far)
  - Agree worth taking to our communities to discuss - AO JamesP/Beat.

- [Low Latency MAVLink Messages for VTOL](https://discord.com/channels/1022170275984457759/1075870345954852865)
  - They are no longer suggesting own message set but want help.
  - AO to HamishW to suggest starter message set.

- [common - un-WIP gimbal messages #1973](https://github.com/mavlink/mavlink/pull/1973#top) - WIP on device
  - Julian thinks we should unwip the manager messages based on:
    - They are deployed
    - initial look at GCS implementation indicates they are suitable
  - The GCS implementation DavidSu. looks like it is heading in right direction, but is not sufficiently compatible yet. David and Julian continuing work.
  - AO HamishW to add PR to re-wip the manager cases. But not necessarily merge until GCS stuff has progress.
  
- [component metadata: add translation docs #498](https://github.com/mavlink/mavlink-devguide/pull/498#top) 
  - Merge

- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix
  - AO JamesP to see if we can get review from PeterB

- [message_definitions: add all_with_development.xml #1924](https://github.com/mavlink/mavlink/pull/1924)
  - Aim is to stop WIP being compiled to releases of tools by accident, making it defacto frozen.
  - Suggestion is to warn by default when a WIP command is built into a library, but allow this to be disabled via a flag.
  - This is still blocked.
  - JamesP seeking more suggestions.

- [New cmakelists #1977](https://github.com/mavlink/mavlink/pull/1977#top)
  - Can't set to use allxml by default as this includes development.xml, and we don't want to suggest that until ^^^ is fixed.
  - No choice but to set common.
  - AO JulianO to take first stab at docs.
  - Should be good to go following reviews, but would like documentation first

- [Added "shortest way" as an option for yaw direction in MAV_CONDITION_YAW #1962](https://github.com/mavlink/mavlink/pull/1962#top)
  - FYI is pending implementation by AndKe.

-->
<!--

- [Specification of board_version in AUTOPILOT_VERSION - #1968](https://github.com/mavlink/mavlink/issues/1968#top)
  - [`AUTOPILOT_VERSION.board_version`](https://mavlink.io/en/messages/common.html#AUTOPILOT_VERSION)
  - What do last and first mean here:
    > HW / board version (last 8 bits should be silicon ID, if any). The first 16 bits of this field specify https://github.com/PX4/PX4-Bootloader/blob/master/board_types.txt

   - PX4 seems to look like: `8: nothing (would be silicon ID) | 8: nothing | 16: board type`
     Which would hint towards saying that the "first 16 bits" of the specs are the lower bits (LSB).
   - APM looks like MSB for board type. Nothing else seems to be used.

   - PX4 layout is (32) 8: nothing (would be silicon ID) | 8: nothing | 16: board type (0), so LSB. ArduPilot appears to be MSB.
     - ThomasB suggests must make whole field flight opaque data. 
     - Maybe. Need to see what QGC says.

- Prearm command - what's the risk 
  - accidentally disarming. So the command definition should specifically be "can only do from disarmed".
  - In very first use, motor attached to servo. 
- [Add control handoff messages for multiple GCS #1954](https://github.com/mavlink/mavlink/pull/1954)
  - Agree strongly with the use case
  - The ownership message won't work as is - no one will implement round-robin notification when broadcast will work.
  - Setting priority in the requestor won't work "psychologically"; users will just set max.
  - The operating pilot always needs to be able to take control in a way that can't be superseded
  - Having the payload thing manage handover with different GCS is good - i.e. GCS do not need to be on same system.
  - Where possible use MAV_CMDs - that way you get an ACK of success.
 
- How indicate/define minimal sets: https://github.com/mavlink/mavlink/pull/1958 - desirables? Profiles?
  - This case doesn't actually make - why force face inwards and not face forward?
  - What we really need is better profiles support. HamishW to propose. 
  - Dialects should be able to override messages in common.xml though - probably best short term process.

- [Added "shortest way" as an option for yaw direction in MAV_CONDITION_YAW #1962](https://github.com/mavlink/mavlink/pull/1962)
  - This makes sense, but we need an implementation before we merge. Also understanding of where this is being done, and other things that might break

- [Indicate preference for COMMAND_INT #1955](https://github.com/mavlink/mavlink/pull/1955) and [Positional NAV command - test wording of scaling recommendation #1956](https://github.com/mavlink/mavlink/pull/1956)
  - The general point here is that we need better ways to indicate where an how things are a) relevant, b) standard.
    For example, consider MAV_CMD_XXXX. Users need to be able to tell 
    - whether it can be used in missions, commands or both? 
    - What vehicles can it be used on and what behaviours make sense for those
    - Whether it is _standard_ for that vehicle type in missions and/or commands.
  - Perhaps instrumentation is the answer here, or some form of profile?



- [COMPONENT METADATA: translation](https://github.com/mavlink/mavlink/pull/1934) 
      - AO JamesP to outline concerns and reasonable steps Beat or others might take to address them.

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

Attendees: ?Hamish, JamesP, JulianO, BeatK, JonasV.


