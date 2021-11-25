## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [Proposal: Support for common flight modes #1750](https://github.com/mavlink/mavlink/pull/1750)
  - Proposal considered good baseline for discussion
  - Appears to have no side-affects - i.e. could co-exist with older systems.
  - Mode in HEARTBEAT as extension field preferred over separate mode message.
    - Various options like using range in custom mode field discussed. Probably not feasible, or prone to implementation risk.
    - Considered risky just because HEARTBEAT is so fundamental.
    - Mode as discussed is autopilot specific, but heartbeat is used by lots of things. Might be benefit in making heartbeat reflect modes for component too.
   - JamesP - get some broad feedback from ArduPilot
   -  AO: HamishW create RFC to encourage better engagement.
    

- [new message radio_status_extensions in development #1748](https://github.com/mavlink/mavlink/pull/1748)
  - We don't know enough about the subset of data suggested - what is provided by the API for their radio. What about other radios
  - What about multiple radios or MIMO radios that support multiple channels? Ids
  - Need more expert technical review
  - AO comment to ask more questions: HamishW - [DONE](https://github.com/mavlink/mavlink/pull/1748#issuecomment-978606993)

- [AP: common: added voltage and current multipliers to BATTERY_STATUS #233](https://github.com/ArduPilot/mavlink/pull/233) and [16-cell support #1747](https://github.com/mavlink/mavlink/pull/1747)
  - Needs a lot more thought - this is already a heavyweight message on systems with many batteries
  - Lorenz - let's propose ambitious redesign that can co-exist for a short period. We keep on having to extend it, so we should think about future proofing.
  - AO next meeting to discuss design options.

- [dev: add new message for component capability #1724](https://github.com/mavlink/mavlink/pull/1724#issuecomment-952385856)
  - Agree this meets requirements.
  - **DONE** AO HamishW to merge.

- [Add MAV_CMD_SELECT_TRIGG_CAM command. #1749](https://github.com/mavlink/mavlink/pull/1749) - selecting current camera in a mission.
  - Concerns 
    - using component ids for addressing - ids are for routing, not identity/type
    - settings outlast the mission.
    - No way for offline planning unless you know the vehicle.
    - Perhaps not the right abstraction - rather than specify the camera, perhaps should specify the function/stream and let the underlying system select the right camera.
    - We keep coming back and doing minor patches to this. Need to start with requirements of camera and gimbal together and make sure that we have the right architecture to deal with this.
  - Long and broad discussion about issues, abstractions, routing of vehicle specific behviour outside of MAVLink, getting proper broad input into design of the fundamentals.
  - General agreement we need to discuss this in more detail, but perhaps in dedicated meeting.
  - A variation of Matej solution might work for prototyping.

Not covered.
- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_](https://github.com/mavlink/mavlink/pull/1737) - better origin indicator than BODY
- PX4/QGC - fix autotune usage to not poll: https://github.com/mavlink/qgroundcontrol/pull/9904#issuecomment-965810396 
  - New message?



<!-- 

# Notes

Pushed to next week

- [WIP tags in enums #1732](https://github.com/mavlink/mavlink/issues/1732) - Wip deprecation? 
  - My feeling was that might be useful to do this while we haven't got enum nesting working properly (i.e. to allow us to mark everything as WIP for changed APIs).
  - What about dialect-specific use of WIP like `OBSTACLE_DISTANCE_3D` in ardupilot. Are they useful in this case?
  - Just did it https://github.com/ArduPilot/pymavlink/pull/592 - but WIP should still turn off 
- [External dialects discussion continued](https://github.com/ArduPilot/pymavlink/pull/578#issuecomment-942759183) - this is a problem with building pymavlink. The C library _appears_ to build fine BUT that is lucky happenstance. The PR address both issues - makes building external dialects explicit (which while not accompanied by much testing is likely to be safer) and building pymavlink.
  - How do we proceed?
- Enum IDX bug fixed but not reviewed - nag.
- Better way to detect packet loss than sequence number (router issues)? Still good for detecting old messages.


<!-- 

# Notes

- How validate "companion" messages like Cellular Status that don't quite fit into the "must be in 2 flight stacks" governance.
  - Some things are harder to validate. For example the cellular status is in a companion and a ground station. The companion code may well not be open source but the functionality is needed to be common for a GCS for multiple systems.
  - The concern/goals here is that things must only go into common if actually common. There must be verification of some kind of implementation and use in multiple stacks.
  - [Governance doc](https://docs.google.com/document/d/1Bb0qF_ldeqGpy3OqtECclrKm00TB1rjZNXCmRopgmio/edit) should guide us here.
  - Upshot, keep this in mind next time we have something similar to integrate to make sure the governance rules can be applied properly.

- Mission feasibility checking + atomic mission uploads ([discussion comes from here](https://github.com/mavlink/mavlink/pull/1710)). 
  - It is not currently possible to guarantee successful upload and validation of a "whole plan" (mission + geofence + rally points) because each part of the plan is uploaded and accepted separately. Therefore any part can only be validated against the other parts that are currently on the vehicle, and if any part fails, the whole plan may be inconsistent.
    - Particularly serious if a mission that contains a landing pattern is invalidated.
  - The approaches used across flight stacks to notify GCS of unfeasible missions (e.g. pre takeoff) are not standardized. It would be useful for a GCS to have a common notification mechanism so that they could implement common behaviour (i.e. marking mission as not executable using the events interface).
  - Whole-mission validation on upload is a potentially expensive operation for flight stacks that keep the mission in memory, as all parts of the plan need to be kept in memory until validated rather than just the part being uploaded
    - How significant this is depends on the size of the plan vs just the size of part of the plan.
    - There are also processor costs to this validation.
  - Some flight stacks support partial mission uploads, which may have other validation requirements
  - Some systems commonly fly with an "invalid" mission so it must be possible to force the mission to fly despite certain types of failures in the validity (but possibly not others). For example, when a mission is dynamically updated, and only a partial mission executes at a time.
  - Broad consensus:
    - Support for atomic upload of whole plan is needed
    - Common way to report and run feasibility check on plan is desirable.
    - Even if a feasibility check is failed, it should still be possible to force a mission to run.
  - We won't resolve this now. Let's defer.

- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669) - do some more cleanup
  - [**DONE**](https://github.com/mavlink/mavlink/pull/1719) AO HamishW to remove WIP on MAV_CMD_SET_CAMERA_ZOOM,  MAV_CMD_SET_CAMERA_FOCUS
  - **DONE** Chase [common: add motor_info message #1695](https://github.com/mavlink/mavlink/pull/1695)  as this is precondition for ESC_INFO
  - Review [MAV_CMD_DO_UPGRADE](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_UPGRADE) usage for WIP. HamishW: opened https://github.com/mavlink/mavlink/pull/1720 to discuss
-->
<!--


- [dev: debug gimbal device joing angles extension #1708](https://github.com/mavlink/mavlink/pull/1708) - need any help to progress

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


Attendees: HamishW, JamesP, JulianO, Matej, Lorenz, Ramon, Thomas Debrunner.