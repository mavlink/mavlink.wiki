## Agenda

General:
* Update from relevant [previous calls](https://github.com/mavlink/mavlink/wiki#previous-meetings)
* Tagged: [issues](https://github.com/mavlink/mavlink/issues?q=is%3Aopen+is%3Aissue+label%3A%22Dev+Call%22), [PR](https://github.com/mavlink/mavlink/pulls?q=is%3Apr+is%3Aopen+label%3A%22Dev+Call%22).

## Agenda

- [Clarify and cross reference home position everywhere](https://github.com/mavlink/mavlink/pull/1836) - OK to merge and ignore whitespace
  - Hamish - whitespace is ugly but non breaking. Allows better docs rendering. Non breaking. Can be improved in generator.
  - JamesP merge - this has been tested.


- [RFC 0018 - Improved Battery Status Reporting #19](https://github.com/mavlink/rfcs/pull/19/files) + [WIP smart battery messages #7](https://github.com/dronecan/DSDL/pull/7) (dronecan)
  - This is basically aligned. A little churn, but probably close enough to prototype.
  - General feeling is that development.xml can merge and basic prototyping be done in the coming weeks.

- WIND_COV - https://github.com/mavlink/mavlink/pull/1845 revamp to WIND_INFO and fix up the field names?
  - AO Julian - Fix up the descriptions with mention that none of the values are covariances. Can then be merged.
  - **AO** HamishW to see if WIND could reasonably be copied across and extended as a less confusing replacement.
    - Yes, but probably not worth it. The main difference is that WIND has a single vector for direction, while WIND_COV breaks the speed up by direction. We could add to WIND but the fields would be extensions, so we'd loose the benefits of the type check for little benefit.

- [SYS_STATUS battery - path for deprecation?](https://github.com/mavlink/mavlink/pull/1847#issuecomment-1136638696)
  - Should battery fields be deprecated.
  - James P. The fields work for the vast majority of cases (single battery vehicles), and forcing a change at this time does not add value.
  - AO HamishW - add some docs about the limits in the SYS_STATUS mesage. - DONE https://github.com/mavlink/mavlink/pull/1850

- [HOME_POSITION - quaternion can have an invalid value](https://github.com/mavlink/mavlink/pull/1843/files) (following issue in [HOME_POSITION Q](https://github.com/mavlink/mavlink/issues/1839))
  - Not possible to provide "just yaw" and indicate other fields in valid.
  - Therefore should either provide all information or indicate all of it is invalid.
  - AO HamishW. Update docs to indicate that. - DONE.

- FYI/Heads up [add joystick to metadata type #1848](https://github.com/mavlink/mavlink/pull/1848)
  - Not clear what the intent is. Need more info to evaluate.

- [Mavlink C header length - looks wrong - can we get some eyes?](https://github.com/mavlink/mavlink-devguide/pull/456#issuecomment-1109202130)
  - Probably the headers aren't being used.
  - AO Hamish to update them and see if anything breaks :-)
  - Reviewed. Headers are fine. Misunderstanding


<!-- 
Follow ups 
- [MAV_WINCH_STATUS_CLUTCH_ENGAGED: clarify definition #1781](https://github.com/mavlink/mavlink/pull/1781) 
  - James to follow up with Randy if this is OK.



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


Attendees: Hamish, JulianO, JamesP,