General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [MAVLink 2.1 a'la tridge](https://github.com/mavlink/rfcs/pull/20)
  - Sounds awesome. Doesn't conflict with other ideas around this.
  - ThomasDb agreed to review and see if he can find holes.
  - JamesP points out the intent was to prototype first. May be some issues to iron out.
  - Lots of other discussions about touch points with web technologies that do not impact the proposal.
  
- [Extend MAV_CMD_NAV_VTOL_TAKEOFF #1875](https://github.com/mavlink/mavlink/pull/1875)
  - Concerns this is complicated and error prone - justifiable case for new message.
  - AO Auturgy to propose what he'd like to see in a new message.
  - HW: Added discussion to issue here: https://github.com/mavlink/mavlink/pull/1875#issuecomment-1276865634

- [Winch extended support #1899](https://github.com/mavlink/mavlink/pull/1899)
  - Hardware unclear - could be a winch with multiple controlable releases, in which case perhaps should be managed by a gripper message. Could be something else.
  - AO Auturgy to follow up with Randy to review.
  - HW - add request for clarification: https://github.com/mavlink/mavlink/pull/1899
- [Airspeed message: update #1900](https://github.com/mavlink/mavlink/pull/1900) - last minute comments?
  - Discussion around CAS or IAS being sent. 
  - Discussion around whether the active/healthy flag information should be otherwise supplied.
  - Auturgy to think about it a little more and comment.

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



## Agenda









- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19) - quick update







<!--

- [MOTOR_INFO message #1895](https://github.com/mavlink/mavlink/pull/1895) - asset tracking?
  - Comments as per https://github.com/mavlink/mavlink/pull/1895#issuecomment-1260586122
  - In summary we want to solve this with as much known about the assets and info required discovered first.
  - The component metadata is our leaning, but might need work to support this.
- [MAV_CMD_COMPONENT_ARM_DISARM - support for prearm #1896](https://github.com/mavlink/mavlink/pull/1896)
  - Opposed due to risk of interfering with ARMing in general. Also in case of specific implementations that don't properly handle the int as float case.
  - James thinks this can be done with the existing approach.
  - I have explained what I can and suggested James and Thomas Rigi discuss offline: https://github.com/mavlink/mavlink/pull/1896#issuecomment-1260598202
- [HIL message support for airflow sensor #1893](https://github.com/mavlink/mavlink/pull/1893) 
  - ArduPilot doesn't use them but not interested in more clutter
  - A little concern around efficiency of bigger messages.
  - Need to understand the pattern - but think it should go on the sensor.
- [Support a return to default speed for DO_CHANGE_SPEED #1890](https://github.com/mavlink/mavlink/pull/1890) - All OK? Better way?
  - All say Aye
  - AO Hamish to merge.
- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_ #1737](https://github.com/mavlink/mavlink/pull/1737) - BODY to UXV, LOCAL to HOME? Others?
  - There is no appetite to change these.
  - BODY and LOCAL are not seen as confusing/worth the churn - they are actually correct terms and well understood.
  - We'd consider other frames if there is a use case and implementation that needs them. 

- [MISSION_CHECKSUM](https://mavlink.io/en/messages/development.html#MISSION_CHECKSUM) - [ArduPilot#20834](https://github.com/ArduPilot/ardupilot/pull/20834)
  - Update ArduPilot doesn't store all the values in mission so checksums won't match.
  - AO HamishW to discuss.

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

Attendees:  Hamish, ThomasDb, JamesP, Yuri K