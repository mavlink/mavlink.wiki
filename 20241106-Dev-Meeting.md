General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


## Agenda


- [Docs: Remove the imported headers for everything except common.xml #2166](https://github.com/mavlink/mavlink/pull/2166) -
  - Agreed. Done

- CRSF pairing [#2163 RC_TYPE for binding](https://github.com/mavlink/mavlink/pull/2163#top) and [#2162 add rc_type_crsf](https://github.com/mavlink/mavlink/pull/2162#top) 
  - Didn't really discuss. But have merged their option with minor changes.

- WIP/development that are public
  - [Standard modes - move to common.xml #2161](https://github.com/mavlink/mavlink/pull/2161#top)
  - [#2165 VELOCITY_LIMITS - move to common.xml](https://github.com/mavlink/mavlink/pull/2165#top)
- WIP that are old with no proved implementation - how do we progress?
  - [#2164 WIFI_NETWORK_SECURITY - wip removal](https://github.com/mavlink/mavlink/pull/2164#top) - next steps for development.xml? - "proposals"?

  In summary, things go into development as a theoretical design, which needs to be validated and tested by prototyping. If that hasn't happened we don't know what was changed in implementation, if anything, or if the software was fit for purpose.
  Upshot, it can't move into common until it has been reviewed, and we reserve the right to remove it even if it is in a release if that is not done.
  

- Better engagement with PX4/ArduPilot/Auterion
  - What doesn't work/What does work
  - What would we like to see?
  - What would we like to achieve?

  To discuss next meeting, but one thing we'd like to manage is making sure that WIP stuff either merges or is removed.

- [#2158 development.xml: First prototype for multi-GCS operation.](https://github.com/mavlink/mavlink/pull/2158/files#top)
  - Agree merge.


Follow up

- [#1472 MAVProxy: add compatability code for MAV_TYPE_VTOL_DUOROTOR rename to…](https://github.com/ArduPilot/MAVProxy/pull/1472#top)
  - We did this two years ago. ArduPilot did not update minimal.xml and if you try this it breaks MAVProxy, which assumes old name.
    Peter is fixing that, but thinks we should have an alias for some time.
  - We have always held we can break enum values as they only require recompile.
  - Peter asserts we need to always work for both old and new values. Or at least for some time. 
  - I think this is unmanageable - they will never update. On the other hand, I don't want to make it impossible for them to update.
  - Can we even alias safely? 
  - ACTION: James to discuss with Peter.
- [#2159 Add a new GPS_FIX_TYPE for RTX satellite corrections](https://github.com/mavlink/mavlink/issues/2159#top) - 
  - We think not needed. But can reopen if we do.
- [#2098 Could we have some kind of sub-protocol to handle multi-GCS configurations in a graceful manner?](https://github.com/mavlink/mavlink/issues/2098#top) 
  - ACTION: Hamish to do final tidy
  - ACTION: James to get on dev call.
- [#2156 Publish Gimbaled LRF distance through mavlink camera protocol](https://github.com/mavlink/mavlink/issues/2156#top)
  - ACTION: Close - can be reopened if more info
- [#2155 TERRAIN_REPORT?](https://github.com/mavlink/mavlink/issues/2155#top) - OK to merge https://github.com/mavlink/mavlink/pull/2157
  - ACTION: James to chase Peter


<!--
- [APM#367 development.xml: RADIO_LINK_STATS message (revised)](https://github.com/ArduPilot/mavlink/pull/367#top) - needs review JamesP (replaces - [#354](https://github.com/ArduPilot/mavlink/pull/354#top))
- [development.xml: add GNSS message #2146](https://github.com/mavlink/mavlink/pull/2146#top) - just for discussion
- [#2144 common: add capability flags for camera and gimbal](https://github.com/mavlink/mavlink/pull/2144#top)

-->

<!-- 

- Docs infrastructure discussion
  - Can we move to Vitepress - Up to Hamish
  - Can we move docs into repo?
    - Benefit is centralised info
    - Cost is lots of people pull in that submodule. Increases side by 10M from 2Mb-ish.
    - Hamish may do this as PR for discussion.
  - Better instrumentation of supported XML automation - FYI hamish working on it.
    
-->

Updates?

JamesP expects to be possibly able to get movement on following in coming months. Tridge busy on other things in coming weeks though.

- [#544 Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544#top)
  - ? James passing to PeterB - we need a clear direction for next steps.
  - Legitimate problem, but we have put enough on PeterB this week.
- [generate WIP warnings on the use of WIP messages in C code #240](https://github.com/ArduPilot/pymavlink/pull/240#top) - get it in as "default off WIP test". That is useful for Beat.
  - Fixed up but stalled again.
  - This is exactly what Tridge proposed and he wrote it, just not merged.
- XSD - can we get these merged?
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - ~[#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)~
  - [Add altitudeOnly attribute #824](https://github.com/ArduPilot/pymavlink/pull/824#top) (part of [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)


<!--
- Packet loss - needs more discussion
- [#2063 Add additional support for parachute](https://github.com/mavlink/mavlink/pull/2063#top) - waiting on test stuff.
-->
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

Attendees: HamishW, JamesP, JulianO 