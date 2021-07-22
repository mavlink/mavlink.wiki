## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [Fence Altitude and Entry / Exit Times](https://github.com/mavlink/mavlink/issues/1657) - 
  - Yes we like the idea, but current idea for implementation is overly constrained. Floor and ceiling should be considered. Perhaps consider the new fence action approach. Also "corridors", cones, etc.
  - **DONE** AO HamishW to [capture discussion in the issue](https://github.com/mavlink/mavlink/issues/1657#issuecomment-884565991).

- [Is COMPONENT_INFORMATION still WIP ? #1656](https://github.com/mavlink/mavlink/issues/1656) - what is outstanding? 
  - Translation discussion is ongoing. Should remain WIP for now.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- [HYGROMETER message](https://github.com/mavlink/mavlink/pull/1646)
  - We don't love the name. However as long as the fields are updated to be bigger we can merge into development.xml.
  - **Done** AO: HamishW to update requirement (and merge once changes are made) 
- [commom.xml: add FUEL_TANK #1659](https://github.com/mavlink/mavlink/pull/1659) - anything else we can add?
  - ArduPilot addressed this use case with a fuel level sensor that mapped to a battery message: https://github.com/ArduPilot/ardupilot/pull/11951. It was recognised that this wasn't as intuitive for users as a FUEL message but made the code a whole lot easier.
  - More discussion required in PX4 community to see if this is desired - might be similar workaround would be better.
  - **[DONE](https://github.com/mavlink/mavlink/pull/1659#issuecomment-884576647)** AO hamish to follow up.


Not discussed:

- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
  - Check romanB created issue. Also JamesP was to follow up with ArduPilot to get more feedback. 
- [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) confirm whether https://github.com/mavlink/mavlink/pull/1648 can go in.
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Follow up with Julian - Old PR closed - did you plan on opening new one to follow up?

<!-- 
Follow up next meeting
- Get development XML stuff into flight stacks
  -  [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation on the way, Julian asked to look at this.
-->

Attendees: JulianOes, JamesP, Seb, HamishW,