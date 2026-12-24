General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [`removed-after` attribute](https://github.com/mavlink/mavlink/pull/2730#pullrequestreview-6489742162) for deprecated items and pushback proceedures. 
  - Removed in "release number"?
- [#2718 common: move SCALED_PRESSURE/2/3 to standard invalid values (NaN, INT16_MAX)](https://github.com/mavlink/mavlink/pull/2718/changes#top)
- [#2714 feat(parachute): add enums and message for parachute status and triggers](https://github.com/mavlink/mavlink/pull/2714/changes#top) (and [#811 docs(parachute): add parachute protocol page](https://github.com/mavlink/mavlink-devguide/pull/811#top))
- [#2704 common: document that text fields might not be NULL terminated](https://github.com/mavlink/mavlink/pull/2704#top)
- Message to get mission/command support is now potentially feasible - https://github.com/mavlink/mavlink/pull/2698/changes#r4779177557
  - Shall we?
- [Clarify ESTIMATOR_STATUS heading ratio description](https://github.com/mavlink/mavlink/pull/2727#top)
#2727


BELOW IS FROM PREVIOUS MEETING - FOR DATA MINE

- Next call Jan 6
- [#2702 Add px4.xml](https://github.com/mavlink/mavlink/pull/2702#issuecomment-7753383411)
  - Good idea for things that "can never migrate to standard.xml
  - AO Matthias to confirm in PX4 dev call is OK.

- [#2642 common: add setpoint fields to NAV_CONTROLLER_OUTPUT](https://github.com/mavlink/mavlink/pull/2642#top) and [#2711 development: add NAV_CONTROLLER_OUTPUT_V2](https://github.com/mavlink/mavlink/pull/2711#top)
  - ArduPilot prefer extensions
  - AO Hamish to fix up the types to uints and cdegs.
  - Final vew this evening.

- [#2655 common: put the arm authorization reason in COMMAND_ACK.progress](https://github.com/mavlink/mavlink/pull/2655#top)
  - There are use cases but this design is not very user friendly in that the subset of notifications are small, and the mechanism to publish to end users is not defined in the command (but in practise is a STATUSTEXT).
  - AO: Hamish to merge as is.
  - AO: Julian to add update on statustext.
- [#2709 common: clarify SCALED_PRESSURE/2/3 descriptions and invalid values](https://github.com/mavlink/mavlink/pull/2709#top)
  - AO HW - merge as is as reflects current behaviour.
  - AO HW - create new PR to consider migration to using NAN as well for values.
- [#2643 Move TARGET_ABSOLUTE and TARGET_RELATIVE from development to common](https://github.com/mavlink/mavlink/pull/2643/changes#top)
  - NOTE, these are good. We'd like to take them. We just need testing confirmation and confirmation that nothign will be broken: https://github.com/mavlink/mavlink/pull/2643
  - AO Matthias to confirm these are not used in Auterion
  - AO Jonas to confirm testing
  - AO Hamish After ^^^ commit changes to development PR then push new PR to common.
- [#2689 ATTITUDE_QUATERNION - move from common to standard](https://github.com/mavlink/mavlink/pull/2689#top)
  - Aggreed
- [#453 common.xml: specify that TUNE_FORMAT.tune is specifically MML](https://github.com/ArduPilot/mavlink/pull/453#top)
  - AO HamishW to create PR to update PLAY_TUNE to link to https://mavlink.io/en/services/tune.html#mavlink_qbasic_play as per PLAY_TUNE_V2
    - https://github.com/mavlink/mavlink-devguide/pull/812
    - https://github.com/mavlink/mavlink/pull/2717
  - AO HamishW to create PR to deprecate PLAY_TUNE_V2. If agreed, Julian will move to PLAY_TUNE in MAVSDK.
    - ?

- [#2707 common: describe MAV_CMD_NAV_WAYPOINT param3 as the leg extension ArduPlane implements](https://github.com/mavlink/mavlink/pull/2707#top)

- [#2594 Move SET_VELOCITY_LIMITS and VELOCITY_LIMITS from development.xml to common.xml](https://github.com/mavlink/mavlink/pull/2594#top)
  - If needed, potential for some change but not desirable.
  - PeterB to check with Leon and if OK merge.

Did not cover:

- [#805 Camera definition: actions, texts and groups among <parameters>](https://github.com/mavlink/mavlink-devguide/issues/805#top)
- [#2648 common: clarify MISSION_START behaviour](https://github.com/mavlink/mavlink/pull/2648#top) 
  - FYI Removed from PX4. Needs another look in update

What happened to these (did not cover)

- [#2681 common: add a fence level for pre-geofence areas](https://github.com/mavlink/mavlink/pull/2681#top) ([PX4#29764 feat(navigator): add drawn pre-geofence areas](https://github.com/PX4/PX4-Autopilot/pull/29764#top))
  - Looks good. Agree in principle. Needs more review.
- [#761 Mission item - separate out to own doc](https://github.com/mavlink/mavlink-devguide/pull/761#top) - Gate preference. What do we do to get this in
- [#2646 [RFC] Flight corridor graph](https://github.com/mavlink/mavlink/issues/2646#top)
  - Peter says latest suggestion to add volume accepted. Needs tweaking but should soon be good to get into dev.
  - Hamish says - confirm how you want it tested.

Attendees: HamishW, JulianOes, PeterBarker, MatthiasG


<!-- TO DATA MINE from last meeting



Not covered:

- [Betaflight](https://github.com/mavlink/mavlink/pull/2652) - top 10 things we hope will be different in 5 years and what we'd like to do now
- [#2655 common: put the arm authorization reason in COMMAND_ACK.progress](https://github.com/mavlink/mavlink/pull/2655#top)
- Energy systems - what next
  - [#2526 update(development): ENERGY_SYSTEM BATTERY and FUEL v2 proposal](https://github.com/mavlink/mavlink/pull/2526#top)
  - [#755 Energy Systems Protocol page (WIP)](https://github.com/mavlink/mavlink-devguide/pull/755#top)







PREVIOUS WEEK CONTENT TO EDIT BEFORE MEETING

Didn't cover





- WIP move/remove actions - UPdate

  - [#2592 common.xml: Remove WIP from BATTERY_INFO](https://github.com/mavlink/mavlink/pull/2592#top) - We might be able to break this.
  - [#2593 common.xml: Remove WIP from TIME_ESTIMATE_TO_TARGET](https://github.com/mavlink/mavlink/pull/2593#top) - Waiting on HamishW to read response.


Progress updates: Not covered.

- [#33734 MAVLink: support mavlink 2.1 32 bit system IDs](https://github.com/ArduPilot/ardupilot/pull/33734#top)
  - Julian Oes to take on end to end test with MAVSDK and initial docs in dev guide.
- [#2571 Proposal: MAV_TUNNEL_PAYLOAD_TYPE value for command authorization credentials](https://github.com/mavlink/mavlink/issues/2571#top)
  - PeterB - reminder on this. See https://github.com/mavlink/mavlink/issues/2571#issuecomment-5690239444
- [#2565 Gimbal Manager V2: It would be nice to know gimbal maximum (and minimum) roll/pitch/yaw rates](https://github.com/mavlink/mavlink/issues/2565#top)

FYI

- [#2585 feat(common): specify packed parameters at @PARAM/param.pck](https://github.com/mavlink/mavlink/pull/2585#top) - still in draft
- [#2590 common.xml: Remove WIP from ESC_INFO and ESC_STATUS](https://github.com/mavlink/mavlink/pull/2590#top) - waiting on review from PeterB





- Discuss how we deal with big picture fixes needed.
  - Huge architecture changes like MAVLink3 are too much.
  - Specific cases are how to manage accumulated cruft
    - How to get changes into Mission Planner so we can start the long tail of deprecation
    - Co-ordinating new thing introduction and old thing deprecation as early as possible.
    - PX4 in particular needs a new process.


-->

<!-- Last meeting stuff to mine

- [#2532 rough out energy_status](https://github.com/mavlink/mavlink/pull/2532#top) - PeterB proposal
  - Proposal interesting. Worth prototyping.
  - AO hamish to update the PR so this works. 
- [RFC#30 - Improve GNSS integrity information reporting](https://github.com/mavlink/rfcs/pull/30#top)
  - Jake added bigger context. How do we move this forward? We really need Tridge to engage or not block.
  - Update PRs and create implementations to prototype. Peter will seek review from ArduPilot partners.

- [#2571 Proposal: MAV_TUNNEL_PAYLOAD_TYPE value for command authorization credentials](https://github.com/mavlink/mavlink/issues/2571#top)
  - No, we don't use tunnels for standard things.
  - Added in [Arm authorization messages](https://github.com/mavlink/mavlink/pull/768#top)#768
  - PX4 use this to query system in param [COM_ARM_AUTH_ID](https://docs.px4.io/main/en/advanced_config/parameter_reference#COM_ARM_AUTH_ID) and then conditions arm immediate behaviour on `COM_ARM_AUTH_MET`.
   Note, emitted by PX4, not gated.
  - What do they use it for.
- [#2566 hasAltitudeOnly: MAV_CMD_NAV_CONTINUE_AND_CHANGE_ALT MAV_CMD_CONDITION_CHANGE_ALT](https://github.com/mavlink/mavlink/pull/2566#top) and [#824 XSD Add hasAltitudeOnly attribute](https://github.com/ArduPilot/pymavlink/pull/824#top)
  - Merge.
NOt covered. 
- [#2546 dev(NAV_CONTROLLER_PROGRESS) - proposal](https://github.com/mavlink/mavlink/pull/2546#top)
- [#2572 common: added reboot to mass storage option](https://github.com/mavlink/mavlink/pull/2572#top)


--------------

PREVIOUS

Not addressed:


- [#2490 Allow identifying Illuminators with IDs](https://github.com/mavlink/mavlink/pull/2490#top)
  - The pattern.
- [#2506 Some dialect XML files are unmaintained and should be clearly marked](https://github.com/mavlink/mavlink/issues/2506#top)
  - AO JamesP - chase icarous

- [Rally plan - VTOL FW approach loiter points](https://github.com/mavlink/mavlink-devguide/pull/712#top)#712
  - We don't hate the approach, just prefer it gets agreed first.
  - https://github.com/mavlink/mavlink-devguide/pull/712#issuecomment-4724868982

- [#2516 MAV_CMD_NAV_TAKEOFF spec clarifications](https://github.com/mavlink/mavlink/pull/2516#top) 
  - FYI clarifications
  - General support for the idea of clarifying these things.
- [#1216 mavgen_c: Helper functions to get MAV_CMD metadata and range check params](https://github.com/ArduPilot/pymavlink/pull/1216#top)
- [#1773 MAV_PROTOCOL_CAPABILITY_SET_POSITION_TARGET_LOCAL_NED etc - more precise](https://github.com/mavlink/mavlink/pull/1773#top) - minor clarifications
- [#2034 Is it worth qualifying "telemetry" or "published", and if so how?](https://github.com/mavlink/mavlink/pull/2034#top)#2034[Is it worth qualifying "telemetry" or "published", and if so how?](https://github.com/mavlink/mavlink/pull/2034#top)

-->
<!--

- [#2500 feat(common): add China GB 46750 Remote ID classification definitions](https://github.com/mavlink/mavlink/pull/2500/changes#top) (following [#2499 Proposal: extend OpenDroneID classification framework for China GB 46750](https://github.com/mavlink/mavlink/issues/2499#top)).
  - Extends ODID messages to allow them to be sent to a China-compliant remote module.
    Note that from the module the behaviours are quite different, but the MAVLink information can be conveyed in common messages.
  - Enum needs to be removed from the item, and WIP added.
  - Prefer not to merge until tested.

LAST MEETING- UNSORTED - Filter before next meeting

- [#2504 Add TRACKING_MESSAGE (id 11045) — companion-computer visual tracking error](https://github.com/mavlink/mavlink/pull/2504#top)
  - Jonas has responded. Author has not.
  - Add note that will close if there is no further discussion/response. DONE.
- [#2511 Clarify meaning of time_usec in many messages.](https://github.com/mavlink/mavlink/issues/2511#top)
  - Propose fix https://github.com/mavlink/mavlink/issues/2511
- [#2508 URML (substrate-neutral robot intent language) — RFC requesting feedback on MAVLink protocol-substrate manifest mapping](https://github.com/mavlink/mavlink/issues/2508#top)
  - Hard to understand
  - AO HamishW add response with what we know. DONE
- FTP URL format : [#2484Component Metadata Parameter "type" enum](https://github.com/mavlink/mavlink/issues/2484#top)
  - Proposals https://github.com/mavlink/mavlink/issues/2484#issuecomment-4607329871

Did not look at
- Terrain data query https://discord.com/channels/1022170275984457759/1022185868317966458 


<!-- TBD from lst week
- [#2492 common.xml: remove reference to specific-leave-angle from LOITER_TURNS commands](https://github.com/mavlink/mavlink/pull/2492#top)
  - JamesP: Yes, but first do due diligence on poster: DoNE https://github.com/mavlink/mavlink/pull/2492#discussion_r3270108826
- [#2477 update(common): Extend CELLULAR_STATUS](https://github.com/mavlink/mavlink/pull/2477/changes#top) 
  - new message is OK. Polite ping to Peter - DONE https://github.com/mavlink/mavlink/pull/2477#issuecomment-4492774511
- [#2493 feat(common): move MAV_CMD_GUIDED_CHANGE_HEADING to common](https://github.com/mavlink/mavlink/pull/2493#top) (was [#2487 development: add MAV_CMD_DO_CHANGE_COURSE command](https://github.com/mavlink/mavlink/pull/2487#top))
  - Looks good - confirm Peter OK too https://github.com/mavlink/mavlink/pull/2493/changes#r3270296076
- [#2420 common.xml: adjust description of MAV_CMD_DO_FLIGHTTERMINATION to loosen constraints](https://github.com/mavlink/mavlink/pull/2420/changes#top) and [#2479 common.xml: allow for FLIGHTTERMINATION to be reversible](https://github.com/mavlink/mavlink/pull/2479#top)
  - New proposed wording OR new flag
  - Agreed we prefer #2420. JamesP to adjust wording.
- FYI [#2480 bug(common): MAV_CMD_DO_SET_ACTUATOR can't be used in missions or cmd_int reliably](https://github.com/mavlink/mavlink/issues/2480#top)
  - Agreed makes sense
- [#2489 feat(common): Add WHEP to VIDEO_STREAM_TYPE enum](https://github.com/mavlink/mavlink/pull/2489#top)#2489[feat(common): Add WHEP to VIDEO_STREAM_TYPE enum](https://github.com/mavlink/mavlink/pull/2489#top)
  - Makes sense - approve/merge
- [#2485 update(common): extend EFI_STATUS](https://github.com/mavlink/mavlink/pull/2485#top)
 - JamesP - perhaps mixing performance and status. Could have separate message.

Did not discuss:

- [#2470 Common: mav-cmd-nav-land alt clarification for multicopters](https://github.com/mavlink/mavlink/pull/2470#top)
  - No, because the landing point is useful.
- [#2471 fix(development): BATTERY_STATUS_V2 proposed changes](https://github.com/mavlink/mavlink/pull/2471#top)
  - SoC makes sense but need ArduPilot review
  - Need more broad consideration of system level battery - new message?
-->





<!-- stuff from last week, possibly to carry over 
- [#2420 common.xml: adjust description of MAV_CMD_DO_FLIGHTTERMINATION to loosen constraints](https://github.com/mavlink/mavlink/pull/2420/changes#top)
  - Not a fan of new alias commands
  - Added a few notes https://github.com/mavlink/mavlink/pull/2420#discussion_r3120673495
  - JamesP to discuss options with Peter/Tridge out of this in coming weeks.

- [#2458 common.xml: add COMMAND_ACK.command_opaque_id](https://github.com/mavlink/mavlink/pull/2458#top)#2458[common.xml: add COMMAND_ACK.command_opaque_id](https://github.com/mavlink/mavlink/pull/2458#top)
  - How do we unblock this?
  - Suggestion: https://github.com/mavlink/mavlink/pull/2458#issuecomment-4292535519

- [#2313 GCS Operator control updates](https://github.com/mavlink/mavlink/pull/2313#top) 
  - FYI David and Peter are now in discussion on this. Better late that never.

- [#2455 Add multi-vehicle sysid disambiguation example](https://github.com/mavlink/mavlink/pull/2455#top)
  - Julian - move it into PYmavlink
  - Suggest: https://github.com/mavlink/mavlink/pull/2455#issuecomment-4292347559

- [#32860 AP_Filesystem: add @MAV_LOG virtual path for FTP log download](https://github.com/ArduPilot/ardupilot/pull/32860#top) - and related PX4 and QGC changes
  - Julian added support for virutal path FTP log. Discovered that ArduPilot does not use date-named files, and that dates are not provided by MAVFTP, making a compatible implementation with current log interface challenging.
  - Agreed that there is general benefit in adding support to MAVFTP for getting the date/timestamp in lists, and the safest way to do this is with a new opcode.
  - Julian to look into

- [#694 docs: clarify SET_MESSAGE_INTERVAL stream rate config per serial port](https://github.com/mavlink/mavlink-devguide/pull/694#top)
  - FYI new contributor doing good work, but which consumes review time.
  - Contribution is important. A): Support as much as you can.

-->
<!-- 
Items not discussed: 

- [#2399 [Discussion] MAV_STANDARD_MODE_SAFE_RECOVERY - allow return mode](https://github.com/mavlink/mavlink/pull/2399#top)
  - FWIW great points in that. See https://github.com/mavlink/mavlink/pull/2399#issuecomment-3678721048
  - HamishW - need to understand why existing standard modes hard to create generic UI for before can progress.
-->

