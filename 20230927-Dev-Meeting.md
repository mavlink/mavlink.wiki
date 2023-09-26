General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [CI is failing Node tests #2040](https://github.com/mavlink/mavlink/issues/2040#top)


<!--
- [#2037 Generate .deb file in CI](https://github.com/mavlink/mavlink/pull/2037#top) - anything we need to know? Versioning/publishing?
  - No objections in principle.
  - Concern is that we don't want to implicitly define a versioning process that we will be forced to follow. Propose version file by git hash.
  - If we do end up doing proper releases there will need to be some mechanism to encapsulate the pymavlink toolchain version and message versions.

- [#2024 common: Add camera instance field to MAV_CMD_IMAGE_START/STOP_CAPTURE](https://github.com/mavlink/mavlink/pull/2024) (and APM [#328 common: Add camera instance field to MAV_CMD_IMAGE_START/STOP_CAPTURE](https://github.com/ArduPilot/mavlink/pull/328#top)) 
  - JamesP and Julian OK with this, and OK to merge now.
  - HamishW happy to wait a little longer.

- [#2027 {Sponsored by Intelliterra} Added MAV_CMD_DO_SET_EMERGENCY for manual emergency setting](https://github.com/mavlink/mavlink/pull/2027#top)
  - JamesP It's not mandatory: ArduPilot set emergency for automated stuff, but not directly via pilot - and already have approved integrations.
  - Julian not opposed.
  - General feeling is that IF you wanted to comply this approach is reasonable.
  - We'll follow normal rules - merge if there is actual implementation/interest from flight stacks. 

- [Move enums in description to real enums 1997](https://github.com/mavlink/mavlink/issues/1997)
  - Yes, it is always a good idea, but some concerns that retrofitting it might break some cases.
  - Suggest that we update all cases with 3 or more options to enums, then revisit the remainer.
  - AO hamish.

- [generate WIP warnings on the use of WIP messages in C code #240](https://github.com/ArduPilot/pymavlink/pull/240#top) - get it in as "default off WIP test". That is useful for Beat. And once in is easier to flip this if we can show it is flawed.
  - JamesP to follow up.

- [#2029 common.xml: MISSION_CURRENT progress notification](https://github.com/mavlink/mavlink/pull/2029#top)
  - This was modified as discussed then modified a bit more. Assume we are all OK with it - holding for a prototype?

Updates:

- [#2015 Add VELOCITY_LIMITS msg](https://github.com/mavlink/mavlink/pull/2015) - no progress - users on holiday
- [Fix Wireshark dissector and add snapshot tests #817](https://github.com/ArduPilot/pymavlink/pull/817#top) - fix went in thank you.
- [#2031 common: extend MANUAL_CONTROL with auxiliary continuous inputs](https://github.com/mavlink/mavlink/pull/2031#top) - fix went in.
-->
<!--

- [#2015 Add VELOCITY_LIMITS msg](https://github.com/mavlink/mavlink/pull/2015)
  - Interesting and useful use-case.
  - Using a message is good as you need to stream this, but should clearly be setter. We see command does not meet use case.
  - If there is a regulatory requirement then you really need confirmation it is working. This is also kind of required by users, who may be seeing an unexpected slow down not related to their own behaviour - a UI needs to be able to show this. 
  - Further, if you move a zoom knob and the vehicle slows down it is good for tuning to be able to show the limiting is working.
  - Hamish not sure whether latching last state is a good idea.
  - James unsure about whether or not limits should apply in failsafes. Matthias says not according to design. HamishW things perhaps that should be stated? FWIW 
  - This can go into development.xml with a setter/getter.
  - Comments added in https://github.com/mavlink/mavlink/pull/2015#issuecomment-1700090555

NOT Discussed



- XSD - can we get these merged?
  - [mavschema.xsd - max, min, increment on field #811](https://github.com/ArduPilot/pymavlink/pull/811 )
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - ~[#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)~
  - [Add altitudeOnly attribute #824](https://github.com/ArduPilot/pymavlink/pull/824#top) (part of [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)

- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix

- Mission feasibility message and command - [discord](https://discord.com/channels/1022170275984457759/1129508414414925994/1131007615971889192) and [historical pr](https://github.com/mavlink/mavlink/pull/1710#issuecomment-937418246)
  - JulianO This could be done as events in the same way as PX4 prearm checks (feasibility checks are run regularly and cached. If the feasibility changes then there is an update of all the issues).
    Reasoning is that this allows for standard and custom feasibility checks and also translation of those texts.
    This could possibly also be done as a message emitted on feasibility change that had both a standard and a custom enum value field - but then you'd have to re work out all the integration for meanings of fields, translations etc.
  - Comments on PR https://github.com/mavlink/MAVSDK/issues/2103#issuecomment-1680187221



-->

<!--
- [Drop support for Python 2 and low 3](https://github.com/ArduPilot/pymavlink/issues/556#issuecomment-1610880559)
  - Python 2 Tridge and PeterB in favour, where drop" is defined as at link.
  - Python 3.5,6,7 - what do we think? 
    - Validator fine on 3.8 as long as fails gracefully.
    - Most cases really don't need to build on 3.7. But possibly related to NVidia issues.
    - James going to have another chat to Peter.



- [Common - Opaque IDs for detecting plan changes #2012](https://github.com/mavlink/mavlink/pull/2012#top)
  - FYI only - looks good. 

- [RADIO_LINK_STATS message #1920](https://github.com/mavlink/mavlink/pull/1920#top)
  - Dronecan co-ordination - https://github.com/dronecan/DSDL/pull/33
  - This is now co-ordinated (Ollie and DroneCan PR can represent same data). 
  - Plan to sit on it until someone wants to do an implementation

- [autodiscover packages in setup.py #835](https://github.com/ArduPilot/pymavlink/pull/835#top)
  - Need a better way to call python generator - from Pymavlink - FIXES that. Needs review

Did not discuss:

- [Add Payload and Autonomy Microservice Support from Marine Dialect #1998](https://github.com/mavlink/mavlink/pull/1998#top)
  - As a dialect it can be added, but will need ranges, less generic name than marine, and clear docs to indicate that it is a dialect
  - Seb didn't turn up to discuss. But we quite like aspects of the proposal.
  - AO Hamish to ping. - Done https://github.com/mavlink/mavlink/pull/1998#issuecomment-1601907570

-->
<!-- 


Updates
- [Replace validator with xmlschema (XSD1.1 compliant) #816 ](https://github.com/ArduPilot/pymavlink/pull/816#top)
  - Note, not done.
- [Added "shortest way" as an option for yaw direction in MAV_CONDITION_YAW #1962](https://github.com/mavlink/mavlink/pull/1962)
  - AO James to get Peter to look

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

Follow ups - Not done.

- [Jump commands - can only be used in missions #1871](https://github.com/mavlink/mavlink/pull/1871)
- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - Brief discussion - not supported on ArduPilot. Supported on PX4 but not exposed in QGC.
- [Yet another effort towards unified gimbal device messages](https://github.com/mavlink/mavlink/issues/1860)
  - Julian - Needs to follow up with OllieW

Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Not done yet.  
-->

Attendees: Hamish, JulianO, JamesP,


