## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Notes

- HamishW probably not attend next meeting (PX4 Dev Summit). Propose abandon.

- [Improve payload deploy specific messages #1855](https://github.com/mavlink/mavlink/pull/1855/files#)
  - Would be good to have feedback from a Winch expert and ArduPilot person.
  - Generally delay can be added if needed.
  - Semantics of a gripper with feedback seem to make more sense to handle in the flight stack.

- [common.xml: add ignition_voltage to EFI_STATUS](https://github.com/mavlink/mavlink/pull/1854/files#)
  - Seems sensible. Generally cool, but let see whether worth making a smaller field?

- [ardupilotmega: add nav_attitude_time command #1852](https://github.com/mavlink/mavlink/pull/1852) - do we want in common? Commit to implement?
  - Use case not clear?, but probably interested
  - Would need to fix param 5 to param 7 so it makes sense.
  - Query Randy about purpose.

- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - This is basically aligned. A little churn, but probably close enough to prototype.
  - General feeling is that development.xml can merge and basic prototyping be done in the coming weeks.
  - Discussion of the "protections"

- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK.


<!-- 

- FYI/Heads up [add joystick to metadata type #1848](https://github.com/mavlink/mavlink/pull/1848)
  - Not clear what the intent is. Need more info to evaluate.
Follow ups


- [Exposing common flight stack defaults](https://github.com/mavlink/mavlink/pull/1297#issuecomment-1118138344) 
  - Many flight stack/vehicle specific values (default mission speed, stall speed etc) must be read by the GCS for mission planning etc. We could create specific getters, but what are the alternatives - standard parameters? 
  - Discussion: We see parameter setting as reasonable. Worth raising next week.

- [Rename and document parameter encoding protocol bits](https://github.com/mavlink/mavlink/pull/1799) ([Associated docs update](https://github.com/mavlink/mavlink-devguide/pull/436)) 
  - PX4 is now emitting the new flag.
- [Seq in message header is useless...](https://github.com/mavlink/mavlink/issues/1821#issuecomment-1075753892)
  - AO add documentation. HamishW still not done
Follow ups 
- [Document TIMESYNC protocol #433](https://github.com/mavlink/mavlink-devguide/pull/433) - use cases - minor things to close this.
- [Component information protocol - move into standard #1806](https://github.com/mavlink/mavlink/pull/1806)
  - FYI only, are keeping the basics and schema component info.
-->


Attendees: Hamish, JulianO,