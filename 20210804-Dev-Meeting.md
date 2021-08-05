## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [common: allow negative temperatures for ESC_INFO message #1663](https://github.com/mavlink/mavlink/pull/1663) - WIP message - are we OK with this?
  - James: What is use case for negative ESC temperatures - low temperature can only improve performance? 
    - Claudio: It is inconsistent with other message temperature reporting and looks odd in GCS to clamp temp low. It is being used in certification to report temperatures.
    - James - that is not a justification: the measurement is not calibrated, so can't be used for certification, even if reported.
    - James - not opposed (not using it). Option is to use bitfield to indicate a value is negative.
  - As WIP it can be broken in theory but this is a compatibility break for ROS. Contact ROS and original author to let them know.
  - HamishW. Post meeting change of opinion from me here: https://github.com/mavlink/mavlink/pull/1663#pullrequestreview-722842830

- [add MAV_CMD_DO_ADSB_OUT_IDENT #1662](https://github.com/mavlink/mavlink/pull/1662) - thoughts?
- [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) confirm whether https://github.com/mavlink/mavlink/pull/1648 can go in.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086

- param FTP 
https://github.com/ArduPilot/ardupilot/issues/3685

A few follow ups

- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
  - Check romanB created issue. Also JamesP was to follow up with ArduPilot to get more feedback. 
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Follow up with Julian - Old PR closed - did you plan on opening new one to follow up?
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
-  [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation on the way, Julian asked to look at this.




Attendees: JulianOes, JamesP, Seb, HamishW, ClaudioM