## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [common: allow any compid to be rebooted #1706](https://github.com/mavlink/mavlink/pull/1706) - better design, removes WIP.
- [MAV_FRAME - better match descriptions to RFC #1700](https://github.com/mavlink/mavlink/pull/1700)
  - Use of "BODY" for vehicle-fixed origin in local frame is clearly a big problem. Can we perhaps declare duplicate enum values with the same meanings and a better conventions. James suggested AHRS or IMU might be options (better than COG).

- [common: add gimbal device joing angles extension #1704](https://github.com/mavlink/mavlink/pull/1704) - sanity check
- [Mission item grouping commands and messages #1687](https://github.com/mavlink/mavlink/pull/1687) - Matej / James discuss concerns
  - All ready to go but the fields changed a bit and we'd like to understand the intent.
- [Add additional common camera parameters #395](https://github.com/mavlink/mavlink-devguide/pull/395) - Matej - review?

<!--

- [Common.xml - WIP message review #1669](https://github.com/mavlink/mavlink/issues/1669) 
  - Good progress. Main push done for now - no need to pursue immediately.

- Version control - cadence, process, notification
  - AO Hamish to create issue with initial proposal.

- [Pl add VIDFPS and VIDFOV to Common Camera Parameters #130](https://github.com/mavlink/mavlink/issues/1306#issuecomment-915771666) - do we need separate common messages for camera and video? Matej/Julian
  - There are lots of camera implementations. Currently none of them have needed separate values for these kinds of settings for video and camera, so there has been no issue so far.
  - There are cases where separate values would be useful.
  - This would makes it easier for the camera implementer if needed
  - This would be more complicated potentially for the GCS.
  - The "summary" of discussion is that we don't want to add the specific video/still variants to the common set right now. 
    - We're there would not be unintended consequences of this - for example that there might need to be even more variants for different modes.
    - Evidence is that what we have now works for a lot of camera.
    - There is nothing to stop you having separate parameters for video/still. This discussion is just whether those are marked common.
    - we would revisit this if someone had a camera and use case where they needed separate values, and was willing to prototype end to end.
      But we don't want to change this as an abstract exercise.
   - EDITED: HamishW. Not quite ready to give up on this. In discussion. 
   - Add https://github.com/mavlink/mavlink/issues/1306#issuecomment-920546037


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


Attendees: JamesP, Seb, HamishW, Julian, Matej, JonasH, AntinasB