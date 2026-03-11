General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [#2428 common: document force-save values to PREFLIGHT_CALIBRATION](https://github.com/mavlink/mavlink/pull/2428#top)
- [#2433 Document sentinel value for missing tslc (time since last communication) in ADSB_VEHICLE and AIS_VESSEL](https://github.com/mavlink/mavlink/issues/2433#top)
- Deprecate MAV_COMPONENT [#2431 minimal: Add multiple gcs component ids](https://github.com/mavlink/mavlink/pull/2431#top)#2431
- [#2420 common.xml: adjust description of MAV_CMD_DO_FLIGHTTERMINATION to loosen constraints](https://github.com/mavlink/mavlink/pull/2420/changes#top)
- [#2425 Extend Autopilot version with base and fmu ids](https://github.com/mavlink/mavlink/pull/2425#top) - update to standard.xml
- [#2426 [development.xml]: add RANGING_BEACON message (ID 513)](https://github.com/mavlink/mavlink/pull/2426#top)
- [#2428 common: document force-save values to PREFLIGHT_CALIBRATION](https://github.com/mavlink/mavlink/pull/2428#top) - alignment
- [#2429 common: document NAV_TAKEOFF param3 autopilot-nav requirement](https://github.com/mavlink/mavlink/pull/2429/changes#top) - alignment
- [#2412 Mark message fields as instance/bitmasks, tweak CAN_FORWARD description](https://github.com/mavlink/mavlink/pull/2412#top)

ITEMS from last week:

- [#2418 Revert PARAM_RESET_CONFIG_DEFAULT to PARAM_RESET_ALL_DEFAULT](https://github.com/mavlink/mavlink/pull/2418#top)
  - see https://github.com/PX4/PX4-Autopilot/blob/main/src/modules/commander/Commander.cpp#L1482
  - General feeling is can revert, using words that are less proscriptive about what is removed - such as factory reset - and definitions that don't make ArduPilot invalid.
  - AO to update.
- [#668 mavftp: Define how virtual drives work](https://github.com/mavlink/mavlink-devguide/pull/668#top)
  - Broadly support - next steps look like check detail of text and prototype.
- [#2405 development: Added RC_CHANNELS_OVERRIDE_V2](https://github.com/mavlink/mavlink/pull/2405#top) - was RADIO_RC_CHANNELS_MASKED
  - RC_CHANNELS_OVERRIDE gets missused - there are almost no cases where you should not be using MANUAL_CONTROL or offboard control.
  - OK to merge into development - if you can convince the flight stack, it is a better message.
  - https://github.com/mavlink/mavlink/pull/2405#pullrequestreview-3856637389


Did not cover
- [#453 common.xml: specify that TUNE_FORMAT.tune is specifically MML](https://github.com/ArduPilot/mavlink/pull/453#top) - see  https://github.com/ArduPilot/mavlink/pull/453#issuecomment-3716614202 and https://github.com/PX4/PX4-Autopilot/pull/26224
  - AO Align PX4 either way https://github.com/PX4/PX4-Autopilot/pull/26224 - to merge.
  - NEXT week discuss alignment of messages. Preference is to deprecate PLAY_TUNE.

TBD from last meeting


- [#2411 common.xml: add GIMBAL_DEVICE_CAP_FLAGS_CAN_POINT_LOCATION_GLOBAL](https://github.com/mavlink/mavlink/pull/2411#top)
  - Julian to propose fix - there are some issues as per https://github.com/mavlink/mavlink/pull/2411#issuecomment-3888115262

Items not discussed: 


- [#2399 [Discussion] MAV_STANDARD_MODE_SAFE_RECOVERY - allow return mode](https://github.com/mavlink/mavlink/pull/2399#top)
  - FWIW great points in that. See https://github.com/mavlink/mavlink/pull/2399#issuecomment-3678721048
  - HamishW - need to understand why existing standard modes hard to create generic UI for before can progress.
- [Defer moving messages for 2 weeks](https://discord.com/channels/1022170275984457759/1419540117823033464) 
  - FYI, this is to support RyanF making MAVROS more robust to MAVLink changes.
- [#2313 GCS Operator control updates](https://github.com/mavlink/mavlink/pull/2313#top) 
  - David ready to give up. PeterB putting more work into reviewing this week.
- [#2403 Move GLOBAL_POSITION msg from development to common](https://github.com/mavlink/mavlink/pull/2403#top)
  - FYI [#2407 GLOBAL_POSITION: move message from dev to standard](https://github.com/mavlink/mavlink/pull/2407#top) - closed
  - Hamish: Some more feedback added. PeterB not happy it changed unexpectedly.
- Alignment plan quick overview
  - Aim is to have 
    - standard contain truly shared content
    - common as a library of interfaces implemented in at least one stack that other stacks will take if they implement the use case. No content that the other flight stack explicitly would not take for design approach reasons.
    - Dialects for single stack implementations that aren't generic, or which other flight stack objects to for architectural/idealogical reasons (such as "has not gone through the MAVLink acceptance process".
    - This is the original intent of those files as of early MAVLink.
    - Common is aspirational - we rarely have the review to truly know if both flight stacks would be completely happy with a design. 
    - Common is necessary - without it there is no difference from standard, and not pipeline for anything to become standard.
  - This discussion added because Peter is doing a lot of work to align common, and seemed to be under the impression that we want common to be in both flight stacks. That is impossible with the open source stacks we work with. Pragmatically the above approach is the best we can hope for.



Attendees: HamishW, Julian O, JamesP

<!--
- When are we around in next month?
  - Push next meeting to Jan 28
- COMPONENT_METADATA - no longer WIP 
  - Update common and also the devguide
- [#2564 MAVSDK Fix manual control inverted r (yaw) axis](https://github.com/mavlink/MAVSDK/pull/2564#top)
  - Testing shows APM, PX4, QGC, MAVSDK don't agree with spec. Change spec https://github.com/mavlink/mavlink/pull/2398
- [Standard mode safe recovery](https://github.com/mavlink/mavlink/pull/2191#issuecomment-3640424047) 
  - Don wants it to be "Return" or similar
  - OK with allowing text of Return mode.
- Alignment work by PeterB - aligns "common" changes made only in ArduPilot/mavlink circa 2022
  - [#2390 common.xml: add and use ENGINE_CONTROL_OPTIONS](https://github.com/mavlink/mavlink/pull/2390#top)
  - [#2391 common.xml: add RELAY_STATUS message](https://github.com/mavlink/mavlink/pull/2391#top)
- [#2395 common.xml: correct SYS_STATUS message description](https://github.com/mavlink/mavlink/pull/2395#top)
- [#2393 common.xml: revert gripper action renames](https://github.com/mavlink/mavlink/pull/2393#top) - fyi
- [#2191 Merge STANDARD_MODE_SAFE_RECOVERY and MAV_STANDARD_MODE_RETURN_HOME](https://github.com/mavlink/mavlink/pull/2191#issuecomment-3634742150)

  - Don necrobumping - but is he right?
- [#1804 Add WATER_CURRENT and DVL messages](https://github.com/mavlink/mavlink/pull/1804#top)

  - FYI stalled, but looks like more BlueRov collaboration. [bazfp](https://github.com/bazfp) hoping to look at it in coming months.


- [#2313 GCS Operator control updates](https://github.com/mavlink/mavlink/pull/2313#top)
  - Needs engagement from ArduPilot - they are the stakeholder.
  - James unclear why the multi-GCS problem is not orthogonal
    - HamishW it is because in this case there is no way for components to know what is in control, and late-requirement for the sole-manual controller int the multi GCS case.
  - AO James to talk to PeterB and/or Tridge and find out whether ArduPilot likely to take the solution, and if so, whether the current design is considered acceptable. 


-->



<!--

- [#2386 Remove WIP ESC_STATUS and ESC_INFO](https://github.com/mavlink/mavlink/pull/2386#top)
  - Julian - Potential to break custom implementations. (Hamish did not understand there were any(
  - AO Existing messages to be deprecated and non-WIP. New messages to be created as discussed. May be delayed so both things can be done at same time.
- [#2385 Rename the jamming and spoofing states within GNSS_INTEGRITY for clarity](https://github.com/mavlink/mavlink/pull/2385#top) - merged - any objection to moving into common? What's the trigger? Will be in PX4 v1.17 and author asserts working as expected.
  - Jake: New Ublox feature for this. Thinks this message looks like a good superset.
    - He will be looking at in new year. We'll hold off removing WIP until Feb and he has had a chance to look at it.
- Remove some of the GitHub "installations" such as appveyor and travis?

From last meeting TBD

- [#2378 State sharing module](https://github.com/mavlink/mavlink/pull/2378/files#top)
  - Needs more input - why not use the existing messages for the telemetry
  - Other commands needed?

- [#2381  AM32_EEPROM](https://github.com/mavlink/mavlink/pull/2381#top) ([#27 AM32 Mavlink Settings Protocol](https://github.com/mavlink/rfcs/pull/27#top)) 
  - Hamish 
    - concerned ArduPilot won't take it - not clear if it is "active opposition".
    - would like to see px4.xml anyway - makes the library of common.xml closer to its stated purpose.
    - But this does not seem all that risky since Jake has stated the dshot command interface in discussion is unlikely to change, and there is a close relationship.
  - Julian - doesn't see it as really different than other interfaces we allow into common.
  - As previously discussed it goes into development.xml and we'll discuss further after testing.


- [#2366 Which encoding should be used in text strings when using mavlink ?](https://github.com/mavlink/mavlink/issues/2366#top)
- [#2359 Move SCALED_PRESSURE (and SCALED_PRESSURE2/3) to standard](https://github.com/mavlink/mavlink/pull/2359#issuecomment-3459177057)
  - is [AIRSPEED](https://mavlink.io/en/messages/common.html#AIRSPEED) Implementable on PX4?
  - Is fused airspeed useful message or should we continue to rely on [`VFR_HUD.airspeed`](https://mavlink.io/en/messages/common.html#VFR_HUD), [CONTROL_SYSTEM_STATE.airspeed](https://mavlink.io/en/messages/common.html#CONTROL_SYSTEM_STATE), [HIGH_LATENCY2.airspeed](https://mavlink.io/en/messages/common.html#HIGH_LATENCY2)
  - AO JulianO to work out if we can usefully output the AIRSPEED

- [#29 Create 0017-fence-altitude.ms](https://github.com/mavlink/rfcs/pull/29/files#top)
  - Looks sane. Some concern future needs might mean these insufficient.
  - Julian suggested we could also add a command to provide altitude for previous case.
  - AO: Lets get it into development and see a prototype.



- [#2376 Deprecated to superseded tagging](https://github.com/mavlink/mavlink/pull/2376#top) - FYI - and protocol version

-->


<!--
- [#2363 Airspeed: move from development to common](https://github.com/mavlink/mavlink/pull/2363#top) 
  - Julian and Hamish this it sux this went into a release while in WIP.
  - Hamish Approved - any objections to merging?
- [#2357 Common: Add ARC_WAYPOINT Nav Command](https://github.com/mavlink/mavlink/pull/2357#top)
RFCs
  - We think this needs to remove the hold param  but otherwise OK.
- [#28 Generic Payload Protocol](https://github.com/mavlink/rfcs/pull/28#top) - please look, will discuss next meeting
  - Thomas has accepted command as well for setting.
  - JakeD thinks this would be useful but would like to see GCS and SITL implementation.
  - I am still not sure about bitmask representations https://github.com/mavlink/rfcs/pull/28#discussion_r2434096073
  - What are our preconditions for testing?
  - https://github.com/mavlink/rfcs/pull/28#issuecomment-3383722916
  - Following discussion we should propose solution to bitmasks. We're not really happy with private testing. The ideal is a MAVSDK server plugin implementation and a QGC implementation. Julian might be sponsored to do this.
- [generate WIP warnings on the use of WIP messages in C code #240](https://github.com/ArduPilot/pymavlink/pull/240#top) 
  - Came up yet again. Amlicar suggested merge too. Who is willing to press the button.
  - Julian pinging Tridge
  - THIS HAS MERGED. 7 years!!!

From prev meeting:

- [#2318 minimal.xml - PROTOCOL_VERSION is not WIP](https://github.com/mavlink/mavlink/pull/2318#top) - Agree it should be in common and docs updated appropriately. Action on Hamish




-->
<!-- From last week




--

- Update governance with rules for migration to standard
- Alignment

  - [APM #409 Align with upstream common for definitions affected by BOOL to MAV_OPTION (#2317)](https://github.com/ArduPilot/mavlink/pull/409#top)
    - Peter not keen on adding due to fact not supported in ArduPilot and might be expected to be.
    - Hamish: Nuts for reasons given in https://github.com/ArduPilot/mavlink/pull/409/files#r2241619487 (i.e. this is a comprehensive block on any movement forward when the solution is that the autopilot reject invalid values.
    - James. Give Peter time to think on it.
  - (merged) [~APM #414 Bring AUTOPILOT_VERSION in-line with mavlink/mavlink~](https://github.com/ArduPilot/mavlink/pull/414/files#top)

Did not discuss:
- [#2288 add latency to vision position related message](https://github.com/mavlink/mavlink/pull/2288/files#top) - request for expertise on this.
- [#1060 XSD: Remove display attribute from fields](https://github.com/ArduPilot/pymavlink/pull/1060#top) - Needs Ardupilot work and review.
- Criteria for these not to be WIP - IMO common but not standard. Still haven't had that discussion.
  - [Component Metadata Protocol (WIP)](https://mavlink.io/en/services/component_information.html)
  - [Events Interface (WIP)](https://mavlink.io/en/services/events.html)
-->


<!--

Marek S. Łukasiewicz (@Maarrk), JamesP

From [20250604](20250604-Dev-Meeting)
- Discuss moving meeting time to allow PeterB to attend.
- [#2273 add: gyrocopter/helicopter hybrid vehicle type](https://github.com/mavlink/mavlink/pull/2273#top)
  - JO It isn't FW gyro heli - unclear how this works.
  - HW just trying to follow the pattern for "standard quadplane naming"
  - @Maarrk - it's a gyrodyne https://en.wikipedia.org/wiki/Gyrodyne - comment added
  - We agree this. AO Hamish to fix up proposals.
- [#2256 Add GLOBAL_POSITION message](https://github.com/mavlink/mavlink/pull/2256#top)
  - Looks like everyone wants this to be something else. Meeting needed to resolve.
history in those docs. When he is ready we will merge it as his own dialect, under his management. 
  - This will help his workflows and make it more visible for possible external adoption.
- [#2255 Boat specific MAVLink](https://github.com/mavlink/mavlink/pull/2255/files#top)
  - Still requires discussion between Tomas and James. Pending response from Tomas. 

2-ago meeting - may require extra discussion

- [MANUAL_CONTROL](https://github.com/mavlink/mavlink/pull/1922#discussion_r2020915135) 
  - Old PR to clarify the way the axis map to thrust.
  - Concern that we don't know what we break if we change the definitions.
  - Attempted to capture discussion here https://github.com/mavlink/mavlink/pull/1922#issuecomment-2791172252
- [#2242 [DISCUSSION] Add BOOLEAN enum for true/false cases](https://github.com/mavlink/mavlink/pull/2242#top) 
  - Discussion continues.
- [#389 ardupilotmega.xml - remove empty parameters](https://github.com/ArduPilot/mavlink/pull/389#top) 
  - Discussed - James to seek review/discussion/consensus in ArduPilot community.
-->


 
<!--

Did not cover

- Deprecate path [mavschema.xsd: add superseded tag #809](https://github.com/ArduPilot/pymavlink/pull/809) - James to chase up again.
- Moving stuff into standard - didn't discuss

- XML update proposals from [IamPete discussion/script](https://github.com/mavlink/mavlink/pull/2206#issuecomment-2635483901)
  - Remove `display="bitmask"` markup now everything has markup in the enum.
    - Note, not used by QGC, but might in theory be used by Others.
    - Note, can I update the dialects? I guess I can do so for the dialects in ArduPilot at least.
  - I want to delete all params marked as "Empty" - this implies "you can reuse". Alternative is to remove empty and add `reserved="False"` to all of them.
- [#2215 common.xml - remove display="bitmask"](https://github.com/mavlink/mavlink/pull/2215#top)
- [#2213 Added payload types for ModalAI vendor use](https://github.com/mavlink/mavlink/pull/2213#top)
- [#2210 Adjust HIGH_LATENCY2 temperature_air field description](https://github.com/mavlink/mavlink/pull/2210/files#top) - agreed merge
- [#2203 MAV_CMD_DO_LAND_START clarifications](https://github.com/mavlink/mavlink/pull/2203#top)
 and [linked issue](https://github.com/mavlink/mavlink/issues/2201#issuecomment-2638370345) - updated, still waiting on response
-->

<!--
- Suggest benefit in attending ArduPilot dev conf and presenting on MAVSDK/MAVLink. 
- common.xml > standard.xml then recreate common.xml and kick out non-standards stuff.
  - Agree broadly we'd like to start moving stuff into standard
  - But not do the whole rename common to standard and then push things out.
  - Precondition is acceptance that flight stacks take standard.xml "as is" - no modifications or omissions.
  - Reversion of original meanings of xml files 
    - standard means "in use by two flight stacks"
    - common means "flight stacks agree to use this as-is if they do this function" 
  - Common currently includes things would not meet above criteria. We will need to work towards ejecting those to dialect, or deprecating and finding a better "common". 
  - For next meeting think about practicalities of what we accept as standard, common etc. 
  
- [#2195 Replace MAV_MODE with MAV_MODE_FLAG.](https://github.com/mavlink/mavlink/pull/2195#top)
  - Is HIL_CONTROL used by anyone? Can we deprecate?
  - Why not just add additional modes.
  - Don't update the deprecated message.
  - Concern about languages where definition of enum requires that the enum is used or warns/errors.
  -
- [#1250 Add setpoint types for position setpoint [DO NOT MERGE]](https://github.com/mavlink/mavlink/pull/1250#top) - worth discussing?
  - Close. No stakeholder, and no interest since posted.
- [#2186 ZOOM_TYPE_RATE](https://github.com/mavlink/mavlink/issues/2186#top) 
  - Option B LGTM. Agreement? Bit concerned about UI
  - Validation requirement?
- [#2190 common - GNSS-specific MSL](https://github.com/mavlink/mavlink/pull/2190#top) 
  - Eyes on this please. James to talk to Tridge.

-->

<!-- 
Stuff below here placeholder TBD for meeting (from last meeting)

- [Can you auto push autopilotmega.xml on a schedule to mavlink/mavlink? #375](https://github.com/ArduPilot/mavlink/issues/375)
  - Done (ish) - manual for now
  - What other files should we drag across - i.e. [which of these are managed by ardupilot?](https://github.com/ArduPilot/mavlink/issues/375#issuecomment-2489941620)
  - Clashes because downstream not in sync https://github.com/mavlink/mavlink/pull/2187
  - AO Hamish to find out who owns the ardupilot dialects - only ardupilotmega.xml and lowerthingy are definitely owned APM.
  - AO James to work on getting upstream sync, either himself or via team
- [#2158 development.xml: First prototype for multi-GCS operation.](https://github.com/mavlink/mavlink/pull/2158/files#top) - progress update
- WIP/development that are public or need to be deleted

  - [#2165 VELOCITY_LIMITS - move to common.xml](https://github.com/mavlink/mavlink/pull/2165#top) 
    - leave for moment
    - AO HamishW to confirm that these won't cahnge.

- WIP/development may need to be deleted:

  In summary, things go into development as a theoretical design, which needs to be validated and tested by prototyping. If that hasn't happened we don't know what was changed in implementation, if anything, or if the software was fit for purpose.
  Upshot, it can't move into common until it has been reviewed, and we reserve the right to remove it even if it is in a release if that is not done.
  
Didn't cover

- Better engagement with PX4/ArduPilot/Auterion
  - What doesn't work/What does work
  - What would we like to see?
  - What would we like to achieve?

Updates?

JamesP expects to be possibly able to get movement on following in coming months. Tridge busy on other things in coming weeks though.

- [#2155 TERRAIN_REPORT?](https://github.com/mavlink/mavlink/issues/2155#top) - OK to merge https://github.com/mavlink/mavlink/pull/2157
  - ACTION: James to chase Peter
- [#544 Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544#top)
  - ? James passing to PeterB - we need a clear direction for next steps.
  - Legitimate problem, but we have put enough on PeterB this week.

- XSD - can we get these merged?
  - [mavschema.xsd: add superseded tag #809 #809](https://github.com/ArduPilot/pymavlink/pull/809)
  - [XSD Schema - there can be at most 7 params #814](https://github.com/ArduPilot/pymavlink/pull/814#top)
  - ~[#821 XSD: MAV_CMD missionOnly attribute](https://github.com/ArduPilot/pymavlink/pull/821#top)~
  - [Add altitudeOnly attribute #824](https://github.com/ArduPilot/pymavlink/pull/824#top) (part of [MAV_CMD_DO_GO_AROUND - isAltitude attribute discussion #1994](https://github.com/mavlink/mavlink/pull/1994#top)

-->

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


