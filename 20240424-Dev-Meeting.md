General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [#2102 common: extend EFI_STATUS with a 'fuel_remaining' field](https://github.com/mavlink/mavlink/pull/2102/files#top)
  - This is a 1:1 map to UAVCAN and it reflects EFI system not fuel tank
  - Battery does wrong thing too, but 2 wrongs don't make a right.
  - Right thing to do is have a general fuel capacity message.
  - AO hamish to propose.
- [#2063 Add additional support for parachute](https://github.com/mavlink/mavlink/pull/2063/files#top)
  - Just an FYI, still being clarified.
- [#2099 common.xml: deprecate MAV_CMD_SET_PARAMETER](https://github.com/mavlink/mavlink/pull/2099#top)
  - Yes, we'll deprecate - very old message with no implementers. But willing to reopen this if needed.
  - AO Hamish to fix up the deprecation date to now and merge
- [#2104 Sending thrust and torque commands with MAVLink](https://github.com/mavlink/mavlink/issues/2104#top)
  - Tech support - close and suggest they create a PR in PX4
- [#2098 Could we have some kind of sub-protocol to handle multi-GCS configurations in a graceful manner?](https://github.com/mavlink/mavlink/issues/2098#top)
  - Needs concrete proposal - more like RFC model IMO
- [RFC MAV_SYS status](https://github.com/mavlink/rfcs/pull/21#discussion_r1568105831)
  - AOI hamish to have another ook 


Any updates on:

- [#2100 [WIP] common.xml: add new frame MAV_FRAME_GLOBAL_VEHICLERELATIVE_ALT](https://github.com/mavlink/mavlink/pull/2100#top)
  - Brief discussion - we both like as it is less ambiguous for users. Follow up with JamesP/Randy/JamesP.
- [#2079 common: add set-camera-lens command](https://github.com/mavlink/mavlink/pull/2079#top) - see [#530 Camera source docs](https://github.com/mavlink/mavlink-devguide/pull/530#top)
  - HW update - think can do by allowing source to be set on stream, and published.
  - Need more engagement from Randy on this.

Updates?

- Should we make requirement in future for tests a MAVSDK client and server side plugin? (fell out of [#2047 Add support for illuminators](https://github.com/mavlink/mavlink/pull/2047#top))
- [#2098 Could we have some kind of sub-protocol to handle multi-GCS configurations in a graceful manner?](https://github.com/mavlink/mavlink/issues/2098#top)
  - Julian not yet looked at. 
- [#2049 No way to get current ROI from vehicle](https://github.com/mavlink/mavlink/issues/2049#top) - Agreed. Waiting on PR
- [#2092 common.xml: deprecate the _INT frames](https://github.com/mavlink/mavlink/pull/2092#top) - Fixed up and merged.
- [#354 development.xml: RADIO_LINK statistics messages](https://github.com/ArduPilot/mavlink/pull/354#top) - FYI only.
  - JamesP to own
- [#2091 DO_FENCE_ENABLE when sent as a command](https://github.com/mavlink/mavlink/pull/2091#top) - merged following discussion
- Versioning? [#2037 Generate .deb file in CI](https://github.com/mavlink/mavlink/pull/2037#top)
  - Hard to see flight stacks taking the versioned version, which reduces the point.
  - The version in the HEARTBEAT is a bit meaningless because no one checks it. Also because it is hard to see how useful it is when so many other things are incompatible. Primarily likely to be useful for big picture Pymavlink changes.
  - Stalled
- [#2088 Common: add MAV_CMD_DO_LAND_REJOIN](https://github.com/mavlink/mavlink/pull/2088/files#top) 
  - Broad acceptance from ArduPilot. PX4 think the use case is narrow, but "might do it this way if we needed to". So its OK but waiting on Pete to merge suggestions

JamesP expects to be possibly able to get movement on following in coming months:

- [#544 Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544#top)
  - ? James passing to PeterB - we need a clear direction for next steps.
  - Legitimate problem, but we have put enough on PeterB this week.
- [generate WIP warnings on the use of WIP messages in C code #240](https://github.com/ArduPilot/pymavlink/pull/240#top) - get it in as "default off WIP test". That is useful for Beat.
  - Fixed up but stalled again.
  - This is exactly what Tridge proposed and he wrote it, just not merged.


<!-- Last week 
- [1946 Convrnience function(s?) blindly copy 16bytes, - even when less are provided... resulting in somehow corrupt packets.](https://github.com/mavlink/mavlink/issues/1946#top)
  - SimonH to propose fix. Done in [Mavgen C: Use strncpy instead of memcpy to pack char[n] fields](https://github.com/ArduPilot/pymavlink/pull/922#top)
#922

- [#2047 Add support for illuminators](https://github.com/mavlink/mavlink/pull/2047#top) 
  - HamishW - AO to respond that we need test suite and logs. Proof of due diligence. 
  - Perhaps also an illuminator microservice doc?
- [#2063 Add additional support for parachute](https://github.com/mavlink/mavlink/pull/2063#top)
  - iterate.

Already went in:

- [#915 MavSchema: Allow 64-bit enum values to be specified](https://github.com/ArduPilot/pymavlink/pull/915) - SimonH - can we get a review from PeterB



Did not look at these:

- [#894 mavschema - 1E2 for scaled unitless values](https://github.com/ArduPilot/pymavlink/pull/894#top)
- [#2062 Proposed addition/clarification of units for EPH, EPV, Azimuth](https://github.com/mavlink/mavlink/issues/2062#top)
  - Hamish to create a PR against XSD for scaling. We'll see how it goes. Done in https://github.com/ArduPilot/pymavlink/pull/894.
  - James follow up on the other scaling PR against XSD.
- [#2055 development: add setter/getters for torque and thrust setpoints](https://github.com/mavlink/mavlink/pull/2055#top) 
  - Chase up Silvan and Leonard again?

Added after meeting:

- [#2012 Common - Opaque IDs for detecting plan changes](https://github.com/mavlink/mavlink/pull/2012#top)
  - FYI, this has been documented: https://mavlink.io/en/services/mission.html#detecting-missionplan-changes
-->

<!--


- [#2029 common.xml: MISSION_CURRENT progress notification](https://github.com/mavlink/mavlink/pull/2029#top)
  - Waiting on Nick to address questions/take up again. But won't be mission specific
- [#2048 Re-use param index 3 for Fence Action](https://github.com/mavlink/mavlink/pull/2048/files#top)
  - FYI paused/closed for now
- [#2049 No way to get current ROI from vehicle](https://github.com/mavlink/mavlink/issues/2049#top)
  - Paused until Nick regains time.

- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix\


- XSD - can we get these merged?
  - [mavschema.xsd - max, min, increment on field #811](https://github.com/ArduPilot/pymavlink/pull/811 )
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - ~[#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)~
  - [Add altitudeOnly attribute #824](https://github.com/ArduPilot/pymavlink/pull/824#top) (part of [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)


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

- [MAVLink 2.1 a'la tridge](https://github.com/mavlink/rfcs/pull/20)
  - Sounds awesome. Doesn't conflict with other ideas around this.
  - ThomasDb agreed to review and see if he can find holes.
  - JamesP points out the intent was to prototype first. May be some issues to iron out.
  - Lots of other discussions about touch points with web technologies that do not impact the proposal.
  
- [add vendor specs for cubepilot #1901](https://github.com/mavlink/mavlink/pull/1901) 
  - Not happy about this - it's lazy. 
  - MAVLink can't stop autopilots accepting this stuff, so we need to be more rigorous about stopping it getting into dialects in the first place.

Follow ups - Not done.

- [Jump commands - can only be used in missions #1871](https://github.com/mavlink/mavlink/pull/1871)
- [Mission item - document values for autocontinue #1868](https://github.com/mavlink/mavlink/pull/1868)
  - Brief discussion - not supported on ArduPilot. Supported on PX4 but not exposed in QGC.

Follow ups:
- AO Hamish - Reserve the MAVLink 1 range - Needs new validator 
-->

Attendees: Hamish, JulianO, JamesP

