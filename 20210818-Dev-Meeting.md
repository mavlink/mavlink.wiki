## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Add additional axis to Manual control, support additional buttons. #1674](https://github.com/mavlink/mavlink/pull/1674)
- [all.xml follow up from Jae](https://github.com/mavlink/mavlink/pull/1453#issuecomment-900033321) - if present
- [move HYGROMETER_SENSOR from development.xml to common.xml #1672](https://github.com/mavlink/mavlink/pull/1672) - what else do we need?
- [represent BASE_MODE field in messages SET_MODE and MAV_CMD_DO_SET_MODE #1673](https://github.com/mavlink/mavlink/pull/1673) - what could this break?
- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669)
- [common: allow negative temperatures for ESC_INFO message #1663](https://github.com/mavlink/mavlink/pull/1663) - finalize discussion if not merged.
- [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) confirm whether https://github.com/mavlink/mavlink/pull/1648 can go in.

<!--
Follow ups

- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
  - JamesP - Roman did not follow up with issue yet. Raised in ArduPilot - not much impact yet. 
  - Discuss once Roman raises issue. Hamish to ping. 
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) -
  - Julian is going to add creating new message to his list.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086
  - Generally "yes this would be good to have". Daniel started discussion at some point.
  - Not sure what appetite there would be to actually make the changes though.
  - AO hamish to gather more information on what different stacks can do and re-raise for further discussion.
-->


Attendees: ?JulianOes, JamesP, Seb, HamishW, ClaudioM