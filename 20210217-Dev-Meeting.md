## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- First meeting using Jitsi!
- [Discussion: COMPONENT_INFORMATION extension #1588](https://github.com/mavlink/mavlink/issues/1588)
  - A number of options discussed - info captured in [this comment](https://github.com/mavlink/mavlink/issues/1588).
  - Taking discussion offline for moment to think about.

- [Component Info](https://mavlink.io/en/services/component_information.html) - should component information data files (not schema) be hosted on mavlink?
  - Discussion last week was that we prefer vehicles to host their component information, but if not, having a default hosted by mavlink would ensure there was a reliable fallback.
  - BeatK feels this is not a particularly big issue:
    - Vast majority of boards could carry this size info onboard without difficulty.
    - Majority do not customise the information we are sending anyway, so we could have PX4 and ArduPilot defaults that would cope for the remainder.
  - HamishW thinks that we are better off recommending than mandating things we can't enforce, and which if used will cost us unnecessary time and effort.
    - Suggests adding comments like "vendors should host component information files on the vehicle if possible. When information is not vehicle hosted, the files must be hosted on an Internet service that can reasonably be expected to outlive the vehicle. Github is recommended for this purpose"
  - If they are likely to ignore that then they are unlikely to use our git repo for the purpose. If they do read that then there is no reason they can't use their own git repo. 
  - No final decision made, but nor are changes going to be made to docs until this is discussed further. 

- [GPS_RTCM_DATA microservice is not documented](https://github.com/mavlink/mavlink/issues/1557) - request for information;
  - BeatK knows all about this. Information provided :-)

- [Support for 2 airspeed sensors](https://github.com/mavlink/mavlink/issues/1584)
  - Lots of discussion - but essentially airspeed can come from multiple sources (both sensors and by calculation), and handling can be by a fallback mechanism or some kind of fusion. We need to know what the message they actually need is, and why, in order to evaluate the request.
  - AO Hamish to add comments - [Done here](https://github.com/mavlink/mavlink/issues/1584#issuecomment-780977849)

- [Add MAV_VTOL_STATE_QC field #1569](https://github.com/mavlink/mavlink/pull/1569) - Robert (owner) attending.
  - Vehicle does not yet exist, this is pre-work.
  - QuadChute is basically turning on multicopter rotors to use as a parachute (in FW flight or transition). Would be used before failsafe parachute as a less severe reaction to failure conditions.
  - Answer from team is "depends on whether quadchute is a real discrete mode with specific handling, or it is just enabling MC mode". If the former then a new state is appropriate, if the later then simply forcing the MC transition is more appropriate.
  - Discussion is that they just need this to happen, so adding a force bit makes sense. 
  - **[DONE](https://github.com/mavlink/mavlink/pull/1569#issuecomment-780984738)** :AO hamish to add this comment. 
- [Add battery faults flags for wrong firmware and battery models #1577](https://github.com/mavlink/mavlink/pull/1577) 
  - Those present OK with this. AO hamish to do final review and merge..

- [MAV_COMPONENT IDs for Smart Battery #1589](https://github.com/mavlink/mavlink/issues/1589)
  - Yes, for MAVLink completeness we need the two ids and also MAV_TYPE_BATTERY.
  - HamishW should document the use of MAV_TYPE etc.


Not covered from Agenda:

- [MAV_CMD_NAV_FENCE_RETURN_POINT](https://github.com/mavlink/mavlink/pull/1573) - Remind James to review. HamishW self merging as "no brainer".
- [Make static and inline prefixes optional #1563](https://github.com/mavlink/mavlink/issues/1563) - reminder James to chat to Peter
- [Introduce image groups to allow for correlating images with surveys #1500](https://github.com/mavlink/mavlink/pull/1500#issuecomment-719012383) - can we progress this?
- [ack waypoints may violate no-fly zone #1566](https://github.com/mavlink/mavlink/pull/1566) - FYI probably IMO a bad idea.
- [Doc outdated: Camera Protocol #298](https://github.com/mavlink/mavlink-devguide/issues/298#issuecomment-742179198) - Carry over
- Start cleanup of common.xml (the easy ones?)
  - Recreate standard by moving common so we get git history?

Attendees: HamishW, JulianO, Robert, Beat (apologies JamesP, Lorenz)