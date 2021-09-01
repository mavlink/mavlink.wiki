## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [Add additional axis to Manual control, support additional buttons. #1674](https://github.com/mavlink/mavlink/pull/1674) - Seems to have converged on interim solution that has no cost if extra features are not used. Any comments?
- [Integrated Camera/Gimbal Systems Documentation #1678](https://github.com/mavlink/mavlink/issues/1678) and [#1306](https://github.com/mavlink/mavlink/issues/1306) - extend common camera keys.
- [common.xml: Set/get local position in FRD, FRU frames #1685](https://github.com/mavlink/mavlink/pull/1685) - Hamish
- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669)
  - [**DONE**](https://github.com/mavlink/mavlink/pull/1690): AO HamishW: Move MISSION_CHANGED to development.xml (useful message, but should not be present without implementation
  - [*DONE*](https://github.com/mavlink/mavlink/pull/1691): AO HamishW: Remove WIP from RAW_RPM - has implementations.
- [Add Mission Manager Component ID #1671](https://github.com/mavlink/mavlink/pull/1671) - Matej - Mission gets managed via companion rather than flight stack. This provides target. Is architecture sane?

- [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) confirm whether https://github.com/mavlink/mavlink/pull/1648 can go in.

- [MAV_LANDED_STATE: add state for preparing for take off #1688](https://github.com/mavlink/mavlink/pull/1688) - adds state prep for takeoff while motors are spooling up but before actually leaving ground. Reflects ArduPilot. Ollie thinks this is a useful two seconds (ish) for doing gimbal stuff that requires a stable platform before taking off (I guess arming etc no good for this?)

Follow up:
- [common: allow negative temperatures for ESC_INFO message #1663](https://github.com/mavlink/mavlink/pull/1663) - ClaudioM
- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Julian is going to add creating new message to his list.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086 - AO Hamish to get more info [NOT DONE]


Attendees: JamesP, Seb, HamishW, Julian, Lorenz