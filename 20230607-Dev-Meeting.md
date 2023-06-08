General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)
  - JamesP: If these aren't being used, do we need them at all.
  - HamishW: Yes. I need something to identify different types for tagging.
  - Decision. Minimise churn. Add `altitudeOnly`. These only apply to param5, 6, 7. Can revisit if needed.

- [Add MAV_RESULT_COMMAND_UNSUPPORTED_MAV_FRAME #2001](https://github.com/mavlink/mavlink/pull/2001#top)
  - Yes. Good idea. Merge.

- [Clarify DO_REPOSITION vs NAV_WAYPOINT #2002](https://github.com/mavlink/mavlink/pull/2002#top)
  - Yes, makes sense. Merge.

- [Do we need a specific way to indicate failsafe triggered?](https://discord.com/channels/1022170275984457759/1022185868317966458/threads/1115293853826691112)
  - No. This can be monitored using MAV_STATE in the HEARTBEAT. Failsafe states are indicated by MAV_STATE_CRITICAL and MAV_STATE_EMERGENCY, and possibly FLIGHT_TERMINATION. Most systems also send events and/or STATUSTEXT.
  - AO Hamish to add (failsafe) to docs
  - AO Julian to add to list to implement emitting emergency on PX4.

- [Add Payload and Autonomy Microservice Support from Marine Dialect #1998](https://github.com/mavlink/mavlink/pull/1998#top)
  - As a dialect it can be added, but will need ranges, less generic name than marine, and clear docs to indicate that it is a dialect
  - To get into the standard we need much further discussion.
  - AO invite them to addend next meeting and discuss.

- [Command int long fixes #1992](https://github.com/mavlink/mavlink/pull/1992#top) - docs updated but lots of follow on.
  - [#1994 MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion](https://github.com/mavlink/mavlink/pull/1994#top)
  - [#1996 MAV_CMD_VIDEO_START_CAPTURE et al change param5/6 to 0 default](https://github.com/mavlink/mavlink/pull/1996#top)
  - [#1995 MAV_CMD_FIXED_MAG_CAL_YAW - help clarify frame and location](https://github.com/mavlink/mavlink/pull/1995#top)
  - [#1993 MAV_CMD_PAYLOAD_PREPARE_DEPLOY - remove note about MISSION_ITEM](https://github.com/mavlink/mavlink/pull/1993#top)

- XSD - can we get these merged?
  - [mavschema.xsd - max, min, increment on field #811](https://github.com/ArduPilot/pymavlink/pull/811 )
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - [#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)

- [Replace validator with xmlschema (XSD1.1 compliant) #816 ](https://github.com/ArduPilot/pymavlink/pull/816#top)
  - Python 3.7. Only a dependence Ubuntu 18  
  - not so much a big deal as you don't build/validated from source usually on things like Jetson. And in fact the only place you need to validate is if adding new messages.
  - Little more work to have lax checking - is that needed?

- [Added "shortest way" as an option for yaw direction in MAV_CONDITION_YAW #1962](https://github.com/mavlink/mavlink/pull/1962)
  - FYIAndeK stuck on ArduPilot bug I think.

- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix
  - AO JamesP to see if we can get review from PeterB

- Need a better way to call python generator - from Pymavlink - get answer?

- [message_definitions: add all_with_development.xml #1924](https://github.com/mavlink/mavlink/pull/1924)
  - JamesP seeking more suggestions.

- [1978 Wireshark mavlink_2_common.lua:9330: bad argument #1 to 'rshift' (number expected, got nil)](https://github.com/mavlink/mavlink/issues/1978#top)
  - Some progress FYI - Roku (Dan Rose) fixed that bug but is looking at other problems with output.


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
 
Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees: Hamish, JamesP, JulianO