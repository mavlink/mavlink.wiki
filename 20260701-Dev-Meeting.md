General:

* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [#2525 Post-quantum authenticated COMMAND_LONG / SET_POSITION_TARGET — does MAVLink have a PQC roadmap?](https://github.com/mavlink/mavlink/issues/2525#top)
  - No we don't, but we can't carry the signature data of this size, or necessarily process it. We don't think it is needed either.
  - AO close issue. Done.
- [#2497 feat(scripts): add MAV_CMD param validation and wire xml_consistency_check.py into CI](https://github.com/mavlink/mavlink/pull/2497#top) 
  - Julian FOR YOU https://github.com/mavlink/mavlink/pull/2497#issuecomment-4677126022
  - AO hamish to check if this needs further mods
- [#33493 Add option bit to accept commands to any system, change default to ignoring](https://github.com/ArduPilot/ardupilot/pull/33493#top)
  - AO Hamish to modify and sent to team to review.
  - Done https://github.com/mavlink/mavlink-devguide/pull/725
- [#2526 update(development): BATTERY_STATUS_V2 remove capacity fields](https://github.com/mavlink/mavlink/pull/2526#top)
  - Much discussion about needs - system energy status vs individual supply status, configuration on different systems means different needs, generic energy vs specific mechanisms, important info vs debug info, functions that we need to convey - such as purpose of energy systems. What does the user need.
  - Hierarchy of messages discussed POWER_STATUS (system), ENERGY_STATUS (generic single-source), BATTERY_STATUS | FUEL_STATUS | ETC, BATTERY_CELL_STATUS (debug). 
  - Hamish concerned that this hierarchy transmits a lot more data - we've been worried about 2 bytes on a battery status, are we willing to send all this? Also going around in circles. Again.
  - AO PeterB going to propose some concrete messages: https://github.com/mavlink/mavlink/pull/2532
- [#2490 Allow identifying Illuminators with IDs](https://github.com/mavlink/mavlink/pull/2490#top)
  - The pattern.
- [#2524 fix(failure injection): change default for all instances](https://github.com/mavlink/mavlink/pull/2524#top)
  - Has bitmask. We OK with it?
- [#33493 Add option bit to accept commands to any system, change default to ignoring](https://github.com/ArduPilot/ardupilot/pull/33493#top) - what is insane and where is it defined.

- [#2500 feat(common): add China GB 46750 Remote ID classification definitions](https://github.com/mavlink/mavlink/pull/2500/changes#top) (following [#2499 Proposal: extend OpenDroneID classification framework for China GB 46750](https://github.com/mavlink/mavlink/issues/2499#top)).
  - Extends ODID messages to allow them to be sent to a China-compliant remote module.
    Not that from the module the behaviours are quite different, but the MAVLink information can be conveyed in common messages.
  - Are we happy to merge/what testing do we need?

- [#2530 MAV_CMD_DO_SET_GLOBAL_ORIGIN: clarify frame is int](https://github.com/mavlink/mavlink/pull/2530/changes#top)
- [#1773 MAV_PROTOCOL_CAPABILITY_SET_POSITION_TARGET_LOCAL_NED etc - more precise](https://github.com/mavlink/mavlink/pull/1773#top) - minor clarifications
- [#1871 Jump commands - can only be used in missions](https://github.com/mavlink/mavlink/pull/1871#top)
  - First use of missionOnly attribute. Use or lose.
- [#2034 Is it worth qualifying "telemetry" or "published", and if so how?](https://github.com/mavlink/mavlink/pull/2034#top)#2034[Is it worth qualifying "telemetry" or "published", and if so how?](https://github.com/mavlink/mavlink/pull/2034#top)

FYI
- [#2485 update(development): add EFI_PERFORMANCE](https://github.com/mavlink/mavlink/pull/2485/changes#top)
  - Waiting on response from Phil - thanks to PeterB for getting some reviewers.

? Attendees: HamishW, Julian O, MatthiasG, JamesP, PeterB


- [Rally plan - VTOL FW approach loiter points](https://github.com/mavlink/mavlink-devguide/pull/712#top)#712
  - We don't hate the approach, just prefer it gets agreed first.
  - https://github.com/mavlink/mavlink-devguide/pull/712#issuecomment-4724868982
- [#2506 Some dialect XML files are unmaintained and should be clearly marked](https://github.com/mavlink/mavlink/issues/2506#top)
  - AO JamesP - chase icarous
- [#2516 MAV_CMD_NAV_TAKEOFF spec clarifications](https://github.com/mavlink/mavlink/pull/2516#top) 
  - FYI clarifications
  - General support for the idea of clarifying these things.
- [#1216 mavgen_c: Helper functions to get MAV_CMD metadata and range check params](https://github.com/ArduPilot/pymavlink/pull/1216#top)



For awareness
- [#2514 common.xml: document invalid values for GPS_INPUT fields](https://github.com/mavlink/mavlink/pull/2514#top)
- [#2513 feat: added new device_ID reservations](https://github.com/mavlink/mavlink/pull/2513#top) 
- [#2518 fix(matrixpilot): Remove dialect and references](https://github.com/mavlink/mavlink/pull/2518#top)#2518[fix(matrixpilot): Remove dialect and references](https://github.com/mavlink/mavlink/pull/2518#top)

Not discussed:
- [#2490 Allow identifying Illuminators with IDs](https://github.com/mavlink/mavlink/pull/2490/changes#top)
  - [Try to hedge our bets?](https://github.com/mavlink/mavlink/pull/2490#issuecomment-4619457473)
- [#2504 Add TRACKING_MESSAGE (id 11045) — companion-computer visual tracking error](https://github.com/mavlink/mavlink/pull/2504#top)





LAST MEETING- UNSORTED - Filter before next meeting


- [#2491 ftp: add ListDirectoryWithTime with change time](https://github.com/mavlink/mavlink/pull/2491#top) - FYI update

 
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

- [#2461 development.xml: GPS:Add granular noise and jamming fields](https://github.com/mavlink/mavlink/pull/2461/changes#top)
  - Closed, but does point out flaws in current approach
  - JamesP - suggest Jake/ARK and Sam/Auterion collaborate.
  - Done https://github.com/mavlink/mavlink/pull/2461#issuecomment-4292281901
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




