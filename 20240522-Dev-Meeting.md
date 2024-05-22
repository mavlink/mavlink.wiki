General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [#2116 ADSB_VEHICLE.squawk octal code is sent as if decimal](https://github.com/mavlink/mavlink/pull/2116)
  - James to chase TomP. But code looks like this is correct.
- [#2111 Set camera ids on messages that might have flight-stack attached cameras](https://github.com/mavlink/mavlink/pull/2111#top)
  - Julian0. Needed on setmode command because current implementations usually require you switch to correct mode before switching to capture in that mode.
  - HamishW: That seems a lot for users and implementers to infer. AO update docs to provide clear instructions.
- [#2115 Tagged releases?](https://github.com/mavlink/mavlink/issues/2115)
  - JulianO not planning this in the short term. 
  - AO HamishW Confirm does not have to be semantic.
  - NOTE: 
    - We could do a semantic patch release if we wanted instead? 
    - `2.3.n` instead of a date stamp? Essentially a promise of a cosmetic update without binary breaks
    - I prefer not to because in theory we'd be implying no new additions on each update.
- [#2107 FUEL_STATUS message proposal](https://github.com/mavlink/mavlink/pull/2107#top)
  - JamesP: Remove battery as type of fuel
  - AO James - get feedback from Tridge
- [#2110 gps: add status and integrity information](https://github.com/mavlink/mavlink/pull/2110#top)
  - AO James - get feedback from Tridge
- [#2063 Add additional support for parachute](https://github.com/mavlink/mavlink/pull/2063#top)
  - Discussion "have we had feedback from manufacturers". Appears @potaito has done so.
  - Get follow up review from @potaito.
- [#885 Add multiplier value for GPS_STATUS.satellite_azimuth where 255 means 360deg](https://github.com/ArduPilot/pymavlink/pull/885#top)
  - AO James to chase up Peter's opinion.

Updates?
- [#354 development.xml: RADIO_LINK statistics messages](https://github.com/ArduPilot/mavlink/pull/354#top) - FYI only.
  - JamesP owns.
- [#2098 Could we have some kind of sub-protocol to handle multi-GCS configurations in a graceful manner?](https://github.com/mavlink/mavlink/issues/2098#top)
  - David on this. 

JamesP expects to be possibly able to get movement on following in coming months:

- [#544 Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544#top)
  - ? James passing to PeterB - we need a clear direction for next steps.
  - Legitimate problem, but we have put enough on PeterB this week.
- [generate WIP warnings on the use of WIP messages in C code #240](https://github.com/ArduPilot/pymavlink/pull/240#top) - get it in as "default off WIP test". That is useful for Beat.
  - Fixed up but stalled again.
  - This is exactly what Tridge proposed and he wrote it, just not merged.
- XSD - can we get these merged?
  - [mavschema.xsd - max, min, increment on field #811](https://github.com/ArduPilot/pymavlink/pull/811 )
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - ~[#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)~
  - [Add altitudeOnly attribute #824](https://github.com/ArduPilot/pymavlink/pull/824#top) (part of [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)


<!-- 
- [#2109 GPS_RTCM_DATA and associated ardupilot code needs to allow more than 4 fragments of RTCM data for multi-gnss on F9P](https://github.com/mavlink/mavlink/issues/2109#top)
  - FYI, waiting on confirmation not a bug.
  - JamesP - easy to clog the link. Need to make sure tradeoffs are known/mitigated.


--- 

Remainder not really discussed.

- [RFC MAV_SYS status](https://github.com/mavlink/rfcs/pull/21#discussion_r1568105831)
  - AOI hamish to have another ook 

-->
<!--
Not addressed/did not look at these:

- Should we make requirement in future for tests a MAVSDK client and server side plugin? (fell out of [#2047 Add support for illuminators](https://github.com/mavlink/mavlink/pull/2047#top))
- [#2079 common: add set-camera-lens command](https://github.com/mavlink/mavlink/pull/2079#top) - see [#530 Camera source docs](https://github.com/mavlink/mavlink-devguide/pull/530#top)
  - HW update - think can do by allowing source to be set on stream, and published.
  - Need more engagement from Randy on this.
- [#894 mavschema - 1E2 for scaled unitless values](https://github.com/ArduPilot/pymavlink/pull/894#top)
- [#2062 Proposed addition/clarification of units for EPH, EPV, Azimuth](https://github.com/mavlink/mavlink/issues/2062#top)
  - Hamish to create a PR against XSD for scaling. We'll see how it goes. Done in https://github.com/ArduPilot/pymavlink/pull/894.
  - James follow up on the other scaling PR against XSD.
- [#2055 development: add setter/getters for torque and thrust setpoints](https://github.com/mavlink/mavlink/pull/2055#top) 
  - Chase up Silvan and Leonard again?
- [1946 Convrnience function(s?) blindly copy 16bytes, - even when less are provided... resulting in somehow corrupt packets.](https://github.com/mavlink/mavlink/issues/1946#top)
  - SimonH to propose fix. Done in [Mavgen C: Use strncpy instead of memcpy to pack char[n] fields](https://github.com/ArduPilot/pymavlink/pull/922#top)
#922
- [mavlink_msg_xxx_decode by mavgen_c does not handle extensions of message properly #684](https://github.com/ArduPilot/pymavlink/issues/684#top) - pymavlink bug fix\
- [Jump commands - can only be used in missions #1871](https://github.com/mavlink/mavlink/pull/1871)

Waiting on others:

- [#2029 common.xml: MISSION_CURRENT progress notification](https://github.com/mavlink/mavlink/pull/2029#top)
  - Waiting on Nick to address questions/take up again. But won't be mission specific
- [#2048 Re-use param index 3 for Fence Action](https://github.com/mavlink/mavlink/pull/2048/files#top)
  - FYI paused/closed for now
- [#2049 No way to get current ROI from vehicle](https://github.com/mavlink/mavlink/issues/2049#top)
  - Paused until Nick regains time.
- [MAVLink 2.1 a'la tridge](https://github.com/mavlink/rfcs/pull/20)

- [Add Payload and Autonomy Microservice Support from Marine Dialect #1998](https://github.com/mavlink/mavlink/pull/1998#top)
  - As a dialect it can be added, but will need ranges, less generic name than marine, and clear docs to indicate that it is a dialect
  - Seb didn't turn up to discuss. But we quite like aspects of the proposal.
  - AO Hamish to ping. - Done https://github.com/mavlink/mavlink/pull/1998#issuecomment-1601907570

-->

<!--
- Mission feasibility message and command - [discord](https://discord.com/channels/1022170275984457759/1129508414414925994/1131007615971889192) and [historical pr](https://github.com/mavlink/mavlink/pull/1710#issuecomment-937418246)
  - JulianO This could be done as events in the same way as PX4 prearm checks (feasibility checks are run regularly and cached. If the feasibility changes then there is an update of all the issues).
    Reasoning is that this allows for standard and custom feasibility checks and also translation of those texts.
    This could possibly also be done as a message emitted on feasibility change that had both a standard and a custom enum value field - but then you'd have to re work out all the integration for meanings of fields, translations etc.
  - Comments on PR https://github.com/mavlink/MAVSDK/issues/2103#issuecomment-1680187221
Updates
- [Replace validator with xmlschema (XSD1.1 compliant) #816 ](https://github.com/ArduPilot/pymavlink/pull/816#top)
  - Note, not done.
-->

Attendees: Hamish, JulianO, JamesP
