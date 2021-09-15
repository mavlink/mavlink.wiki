## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Mission item grouping commands and messages #1687](https://github.com/mavlink/mavlink/pull/1687) - Matej / James discuss concerns
- [Pl add VIDFPS and VIDFOV to Common Camera Parameters #130](https://github.com/mavlink/mavlink/issues/1306#issuecomment-915771666) - do we need separate common messages? Matej/Julian
- Version control - cadence, process, notification
- Mission run sequence if no takeoff item or non-zero start item - using [MAV_CMD_MISSION_START](http://mavlink.io/en/messages/common.html#MAV_CMD_MISSION_START) for discussion:
  - if landed, should vehicle arm when it gets command?
  - What if the first item is not a "takeoff" (either not present, or "skipped"). PX4 auto-inserts takeoff for MC and VTOL - but hovers to first item. Not sure on FW/other vehicles.
- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669) 
  - any more we know we can un-WIP?
  - FYI moved MISSION_CHANGED, MISSION_CHECKSUM, PARAM_TRANSACTIONS to development.xml. Added back command for per-fence action.

- [common: add motor_info message #1695](https://github.com/mavlink/mavlink/pull/1695) - we basically happy? 
Follow up
- [Integrated Camera/Gimbal Systems Documentation #1678](https://github.com/mavlink/mavlink/issues/1678) and [#1306](https://github.com/mavlink/mavlink/issues/1306) - Julian - How is this going?
- [common.xml: Set/get local position in FRD, FRU frames #1685](https://github.com/mavlink/mavlink/pull/1685) - Hamish
  - Frames now understood (by me). 
  - Can we progress the RFC. 
  - OK with me proposing new doc variant.

Other:
- [20210901](20210901-Dev-Meeting) Docs need to be revisited in terms of structure - HamishW - not done
- [MAV_LANDED_STATE: add state for preparing for take off #1688](https://github.com/mavlink/mavlink/pull/1688) - any open actions on this?
- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Julian is going to add creating new message to his list.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086 - AO Hamish to get more info [NOT DONE]

<!--
## Notes




--> 

Attendees: ?JamesP, Seb, HamishW, Julian, Lorenz