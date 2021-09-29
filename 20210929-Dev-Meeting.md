## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [common: allow any compid to be rebooted #1706](https://github.com/mavlink/mavlink/pull/1706) - better design, removes WIP.
  - Agree merge. Done.

- [MAV_FRAME - better match descriptions to RFC #1700](https://github.com/mavlink/mavlink/pull/1700)
  - Use of "BODY" for vehicle-fixed origin in local frame is clearly a big problem. Can we perhaps declare duplicate enum values with the same meanings and a better conventions. James suggested AHRS or IMU might be options (better than COG).
  - Dev call assessment - merge as it is (DONE) as this improves clarity significantly. Open issue/PR to further discuss the use of "BODY" as origin.

- [common: add gimbal device joing angles extension #1704](https://github.com/mavlink/mavlink/pull/1704) 
  - Concern that this might be a "tip of the iceberg" indicating other missing information or flaws in the design.
  - Suggest separate message to allow easy iteration/prototyping. 
  - AO on Julian - DONE: https://github.com/mavlink/mavlink/pull/1708

## Agenda

- [Mission item grouping commands and messages #1687](https://github.com/mavlink/mavlink/pull/1687) - Matej / James discuss concerns
  - All ready to go but the fields changed a bit and we'd like to understand the intent.
- [Add additional common camera parameters #395](https://github.com/mavlink/mavlink-devguide/pull/395) - Matej - review?
- MISSION_CHECKSUM
<!--

- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669) 
  - Good progress. Main push done for now - no need to pursue immediately.

- Version control - cadence, process, notification
  - AO Hamish to create issue with initial proposal


- [MAV_CMD_MISSION_START](http://mavlink.io/en/messages/common.html#MAV_CMD_MISSION_START) for discussion "can we be more explicit about behaviour"
  - AO HamishW create PR for discussion - Done [MAV_CMD_MISSION_START - more explicit about takeoff](https://github.com/mavlink/mavlink/pull/1699)

- [Integrated Camera/Gimbal Systems Documentation #1678](https://github.com/mavlink/mavlink/issues/1678) and [#1306](https://github.com/mavlink/mavlink/issues/1306) 
  - Julian - ongoing. Nothing to report yet.

- [common: add motor_info message #1695](https://github.com/mavlink/mavlink/pull/1695) 
  - James to add additional feedback.
  - Hamish noted that pushing motor stuff to development.xml while this impacts common due to ESC stuff might be "irritating". James to confirm whether the motor stuff needs to go to dev.

- [common.xml: Set/get local position in FRD, FRU frames #1685](https://github.com/mavlink/mavlink/pull/1685) - Hamish
  - Can we progress the RFC. 
    - Not clear if this process is "alive". Defer to Lorenz
  - General agreement that rewording common.xml to match the RFC terminology seems OK. AO Hamish to try it.

Not covered
- [20210901](20210901-Dev-Meeting) Docs need to be revisited in terms of structure - HamishW - not done
- [MAV_LANDED_STATE: add state for preparing for take off #1688](https://github.com/mavlink/mavlink/pull/1688) - any open actions on this?
- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Julian is going to add creating new message to his list.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086 - AO Hamish to get more info [NOT DONE]
-->


Attendees: JamesP, Seb, HamishW, JulianO, Matej, Lorenz