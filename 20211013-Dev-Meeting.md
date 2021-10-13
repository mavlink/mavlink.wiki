## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).


- [specify invalid value for MAV_CMD_NAV_VTOL_LAND.param7 (ground altitude) #1716](https://github.com/mavlink/mavlink/pull/1716)
- How validate "companion" messages like Cellular Status that don't quite fit into the "must be in 2 flight stacks" governance.

- External dialects - more problems than they are work?
  - hard to [implement as per this](https://github.com/ArduPilot/pymavlink/pull/578#issuecomment-935287060)
  - is there value in supporting folder structure (external or nested). What? I.e. is this work worth the cost anyway. 
  - If not, options for external dialects
    - move to main folder, remove altogether, state that we don't build them?

- Enum problem not yet fixed. 
  - Possible solution is to simplify things my modifying the C generator to build header similar to Python lib - a single top level dialect.
    - Is this feasible - costs, risks, benefits?
  - IDX bug fixed but needs review

- Mission feasibility checking + atomic mission uploads 
  - discussion [comes from here](https://github.com/mavlink/mavlink/pull/1710). Essentially there is no non-hacky way to validate the parts of a plan against each other without atomic upload of the whole plan. Do/can we support that?
  - What about in-flight uploads?
  - More generally, some feasibility testing makes sense only at flight time - so need to consider best ways to report pre-flight feasbility separate to upload.

<!--

- MAV_FRAME - propose alternative names
  - Follows on from [MAV_FRAME - better match descriptions to RFC #1700](https://github.com/mavlink/mavlink/pull/1700)
  - After resolved, look at [common.xml: Set/get local position in FRD, FRU frames #1685](https://github.com/mavlink/mavlink/pull/1685)

- [dev: debug gimbal device joing angles extension #1708](https://github.com/mavlink/mavlink/pull/1708) - need any help to progress

- [Mission item grouping commands and messages #1687](https://github.com/mavlink/mavlink/pull/1687) - merged, but might want to chase up with Matej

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


Not covered
- [20210901](20210901-Dev-Meeting) Docs need to be revisited in terms of structure - HamishW - not done
- [MAV_LANDED_STATE: add state for preparing for take off #1688](https://github.com/mavlink/mavlink/pull/1688) - any open actions on this?
- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650) - Julian is going to add creating new message to his list.
- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder. James still considering best way forward for this, but understands its importance.
- Common calibration protocol(s)? https://github.com/mavlink/mavlink/issues/1660#issuecomment-888046086 - AO Hamish to get more info [NOT DONE]
-->


Attendees: ?JamesP, Seb, HamishW, JulianO, Matej, Lorenz