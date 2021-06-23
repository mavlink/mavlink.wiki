## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- Next meeting JulianO and HamishW will be on holiday.

- [VTOL Safe Area](https://docs.google.com/document/d/1h7nk1NU4Yvdk_voEHpV8AKr3J8-rSS9BHOi2SsJEGtg/edit?usp=sharing) - RomanB
  - Rally points for VTOLs - with additional information about save areas to land and appropriate exit/entry. 
  - Love the concept - better to be able to define safe landing at multiple places rather than the "use mission landing" approach that only works for one destination.
  - Dev call recommends new command for defining the type of "point". Dev call not clear on whether it is still considered a "rally point" and stored in rally point data area (HamishW - I am, IMO it is conceptually a rally point. Don't care where it is stored but would be stored via same mechanisms).
  - Dev call recommends getting more input from other VTOL vendors.
  - AO RomanB to create issue and link this - as area for discussion. Link in MichaelDb (@WickedShell). Share with team/James.
  - AO JamesP attempt to get feedback other VTOL vendors in ArduPilot community.

- [common: specify how to deactivate termination #1649](https://github.com/mavlink/mavlink/pull/1649)
  - General agreement "termination is irreversible"
  - AO JulianO to see if use of using param1=0 for undoing termination in PX4 can be removed. Then we will update this message to confirm that non-1 values are ignored.

- [Fix up enum generation](https://github.com/ArduPilot/pymavlink/pull/544) - reminder mk2
  - HamishW: Fixed up Pymavlink. 
  - James: Wont this flow through to all cases.
  - HamishW: Yes. All cases work around the bug, so fixes need to be made. Best if these are made by someone with expertise.
  - AO: James to follow up.

- [HIGH LATENCY](https://github.com/mavlink/mavlink-devguide/pull/368)
  - General discussion about this PR. No specific conclusion. Will rejoin discussion if needed.

- [HYGROMETER message](https://github.com/mavlink/mavlink/pull/1646) - measures temp and humidity. Intent is for heat control of airspeed sensor. The command part is via UAVCAN
  - Use case is reporting on temp of heated airspeed sensor. The temp control is already automated so not clear why we need to report this.
  - HamishW - OK with it as a sensor message only
  - AO James is talking to CUAV about this and will report back. (HW - added note about this to PR)

- [TIMESYNC](https://github.com/mavlink/mavlink/pull/1650)
  - Dev call agreed does not make sense to extend old message as this would force APM do continue to use old hack.
  - We know the message with target sysid/compid will address the known issue, but not whether there are are better ways to do this/other things we should be doing.
  - AO JulianO - close old PR. Open PR for new message with the target address fields. Attempt to get advice from MKabir and others on whether it is best approach.


Did not discuss
- (Lorenz not present) [MAV_CMD_PAYLOAD_CONTROL_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_CONTROL_DEPLOY), [MAV_CMD_PAYLOAD_PREPARE_DEPLOY](https://mavlink.io/en/messages/common.html#MAV_CMD_PAYLOAD_PREPARE_DEPLOY), [MAV_CMD_NAV_PAYLOAD_PLACE](https://mavlink.io/en/messages/common.html#MAV_CMD_NAV_PAYLOAD_PLACE) confirm whether https://github.com/mavlink/mavlink/pull/1648 can go in.



<!-- 
Follow up next meeting
- Get development XML stuff into flight stacks
  -  [MISSION_CHECKSUM](https://github.com/mavlink/mavlink/pull/1611#issuecomment-833111006) - ArduPilot implementation on the way, Julian asked to look at this.
-->

Attendees: JulianOes, JamesP, Seb, HamishW, RomanBapst