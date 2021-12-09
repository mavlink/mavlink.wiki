## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- [RFC 0016 - Mavlink Standard Modes](https://github.com/mavlink/rfcs/pull/17) - update to [Proposal: Support for common flight modes #1750](https://github.com/mavlink/mavlink/pull/1750) 
  - Generally supportive.
  - Some concerns about heartbeat addition - mode isn't relevant to components and shouldn't be there - are we making it harder for ourselves by adding now.
  - Concern that the return mode is too general - to a user a rally point return looks like a flyaway. Splitting into own mode allows the GCS to inform the user something different might be happening.
  - Discussion about possible options - e.g. what is cost of using custom mode to infer standard mode so we don't update heartbeat.
  - Aim to move this forward so we can move to acceptance in next meeting.
  - [DONE](https://github.com/mavlink/rfcs/pull/17#issuecomment-989433536) AO HamishW to update RFC.

- Component status information discussion
  - James 
    > We can generically query static info about a component using the component information service. 
      However it feels like we keep on reinventing the wheel on having generic status update - i.e we create gimbal status, radio status,
      Should we be looking at a generic component based mechanism to allow the vehicle to publish status about components - e.g. a component status definition file.
   - Julian takes view that this just changes where we do standardisation, and hence serves no purpose. It would not serve the same purpose as component info, which is to expose genuinely internal and highly configurable behaviour in a standard way
  - End result was that the conclusion is Events interface is the standard way of reporting non-standard status.

- [new message radio_status_extensions in development #1748](https://github.com/mavlink/mavlink/pull/1748)
  - We're waiting on more suggestions from MartinaR (Auterion)

- Component support flags should be versioned? (originates here [Component Information Basics: add camera cap flag #1752](https://github.com/mavlink/mavlink/pull/1752)  )
  - HamishW - we keep on adding support flags to things for the reason that we don't have "microservice versioning protocol".
  - We don't have to have that protocol, but we do need to clearly identify how we work with flags 'n'such. 
  - Propose we continue to use flags but we always number them. 
  - Briefly discussed holes in story for camera - need to work out what the old messages are used for/where and document as v1.

Did not discuss. 
- [AP: common: added voltage and current multipliers to BATTERY_STATUS #233](https://github.com/ArduPilot/mavlink/pull/233) and [16-cell support #1747](https://github.com/mavlink/mavlink/pull/1747)
  - From last meeting "AO next meeting to discuss design options."
- [Add MAV_CMD_SELECT_TRIGG_CAM command. #1749](https://github.com/mavlink/mavlink/pull/1749) - selecting current camera in a mission.
  - Any more to do here?
- [DISCUSS: MAV_FRAME_BODY_ to MAV_FRAME_MAV_](https://github.com/mavlink/mavlink/pull/1737) - better origin indicator than BODY
- PX4/QGC - fix autotune usage to not poll: https://github.com/mavlink/qgroundcontrol/pull/9904#issuecomment-965810396 
  - New message?



<!-- 

Other backlog things we might discuss

- [WIP tags in enums #1732](https://github.com/mavlink/mavlink/issues/1732) - Wip deprecation? 
  - My feeling was that might be useful to do this while we haven't got enum nesting working properly (i.e. to allow us to mark everything as WIP for changed APIs).
  - What about dialect-specific use of WIP like `OBSTACLE_DISTANCE_3D` in ardupilot. Are they useful in this case?
  - Just did it https://github.com/ArduPilot/pymavlink/pull/592 - but WIP should still turn off 
- [External dialects discussion continued](https://github.com/ArduPilot/pymavlink/pull/578#issuecomment-942759183) - this is a problem with building pymavlink. The C library _appears_ to build fine BUT that is lucky happenstance. The PR address both issues - makes building external dialects explicit (which while not accompanied by much testing is likely to be safer) and building pymavlink.
  - How do we proceed?
- Enum IDX bug fixed but not reviewed - nag.
- Better way to detect packet loss than sequence number (router issues)? Still good for detecting old messages.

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



Attendees: ?HamishW, JamesP, JulianO, Matej, Lorenz, Ramon, Thomas Debrunner.